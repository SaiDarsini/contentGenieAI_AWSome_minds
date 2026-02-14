# Design Document: ContentGenie AI

## Overview

ContentGenie AI is a serverless, event-driven content intelligence platform built on AWS services. The system processes video and text content through a pipeline of AI services to generate platform-optimized outputs including captions, hashtags, summaries, translations, and engagement suggestions.

The architecture follows a microservices pattern where each Lambda function handles a specific domain (upload, transcription, summarization, translation, etc.), communicating through asynchronous events and shared data storage. This design enables independent scaling, fault isolation, and parallel processing of content through multiple AI services.

Key design principles:
- **Serverless-first**: Leverage AWS Lambda for compute to minimize operational overhead
- **Event-driven**: Use asynchronous processing for long-running AI operations
- **Stateless services**: Store all state in DynamoDB and S3 for scalability
- **Fail-safe**: Implement retry logic and graceful degradation
- **Multi-tenancy**: Support multiple users with isolated data and rate limiting

## Architecture

### High-Level Architecture

```mermaid
graph TB
    Client[Content Creator Client]
    
    Client -->|HTTPS| APIGW[API Gateway]
    
    APIGW -->|Invoke| AuthLambda[Auth Lambda]
    APIGW -->|Invoke| UploadLambda[Upload Lambda]
    APIGW -->|Invoke| StatusLambda[Status Lambda]
    APIGW -->|Invoke| ResultsLambda[Results Lambda]
    APIGW -->|Invoke| DeleteLambda[Delete Lambda]
    
    UploadLambda -->|Store| S3[S3 Bucket]
    UploadLambda -->|Write metadata| DDB[(DynamoDB)]
    UploadLambda -->|Trigger| EventBridge[EventBridge]
    
    EventBridge -->|Video uploaded| TranscribeLambda[Transcribe Lambda]
    EventBridge -->|Text ready| ProcessLambda[Process Lambda]
    
    TranscribeLambda -->|Start job| Transcribe[Amazon Transcribe]
    Transcribe -->|Completion event| EventBridge
    EventBridge -->|Transcription complete| ProcessLambda
    
    ProcessLambda -->|Invoke| Bedrock[Amazon Bedrock]
    ProcessLambda -->|Invoke| Comprehend[Amazon Comprehend]
    ProcessLambda -->|Invoke| Translate[Amazon Translate]
    ProcessLambda -->|Write results| DDB
    
    StatusLambda -->|Query| DDB
    ResultsLambda -->|Query| DDB
    DeleteLambda -->|Delete| S3
    DeleteLambda -->|Delete| DDB
```

### Request Flow

1. **Upload Flow**:
   - Client authenticates via API Gateway
   - Upload Lambda generates presigned S3 URL
   - Client uploads content directly to S3
   - Upload Lambda writes metadata to DynamoDB
   - EventBridge triggers appropriate processing pipeline

2. **Processing Flow**:
   - For videos: Transcribe Lambda → Transcription Service → Process Lambda
   - For text: Process Lambda directly
   - Process Lambda orchestrates parallel calls to Bedrock, Comprehend, and Translate
   - Results written to DynamoDB with content ID as partition key

3. **Retrieval Flow**:
   - Client polls Status Lambda for processing status
   - When complete, Results Lambda retrieves all outputs from DynamoDB
   - Results returned as structured JSON

## Components and Interfaces

### API Gateway

**Responsibility**: Entry point for all client requests, handles authentication, rate limiting, and request routing.

**Endpoints**:
- `POST /upload` - Initiate content upload
- `GET /status/{contentId}` - Check processing status
- `GET /results/{contentId}` - Retrieve generated outputs
- `DELETE /content/{contentId}` - Delete content and data
- `POST /auth/token` - Authenticate and get API token

**Authentication**: API key or OAuth 2.0 bearer tokens

**Rate Limiting**: 100 requests per minute per user using API Gateway throttling

### Upload Lambda

**Responsibility**: Handle content upload initialization and metadata storage.

**Interface**:
```typescript
interface UploadRequest {
  contentType: 'video' | 'text';
  fileName: string;
  fileSize: number;
  metadata?: Record<string, string>;
}

interface UploadResponse {
  contentId: string;
  uploadUrl: string;
  expiresAt: number;
}

function handleUpload(request: UploadRequest): UploadResponse
```

**Behavior**:
- Validates file size limits (5GB for video, 10MB for text)
- Generates unique content ID (UUID v4)
- Creates presigned S3 URL with 15-minute expiration
- Writes initial metadata to DynamoDB with status "pending"
- Returns upload URL to client

### Transcribe Lambda

**Responsibility**: Orchestrate video transcription using Amazon Transcribe.

**Interface**:
```typescript
interface TranscribeEvent {
  contentId: string;
  s3Bucket: string;
  s3Key: string;
  language?: string;
}

interface TranscriptionResult {
  contentId: string;
  transcript: string;
  segments: Array<{
    text: string;
    startTime: number;
    endTime: number;
  }>;
}

function startTranscription(event: TranscribeEvent): Promise<void>
function handleTranscriptionComplete(jobName: string): Promise<TranscriptionResult>
```

**Behavior**:
- Starts Amazon Transcribe job with automatic language detection
- Supports English and 9 Indian regional languages
- Polls or receives completion event from Transcribe
- Extracts transcript with timestamps
- Writes transcript to DynamoDB
- Triggers ProcessLambda via EventBridge

### Process Lambda

**Responsibility**: Orchestrate all AI processing tasks in parallel.

**Interface**:
```typescript
interface ProcessEvent {
  contentId: string;
  text: string;
  platforms: Array<'youtube' | 'instagram' | 'linkedin' | 'twitter'>;
  targetLanguages?: string[];
}

interface ProcessingResults {
  contentId: string;
  summary: string;
  captions: Record<string, string>;
  hashtags: Array<{tag: string, score: number}>;
  reelScript: ReelScript;
  sentiment: SentimentResult;
  translations: Record<string, string>;
  engagementSuggestions: EngagementSuggestions;
}

function processContent(event: ProcessEvent): Promise<ProcessingResults>
```

**Behavior**:
- Receives text content (from upload or transcription)
- Invokes AI services in parallel:
  - Bedrock for summarization, captions, reel scripts, engagement suggestions
  - Comprehend for sentiment analysis
  - Translate for multi-language translations
- Aggregates all results
- Writes complete results to DynamoDB
- Updates status to "completed"

### Bedrock Integration

**Responsibility**: Generate summaries, captions, reel scripts, hashtags, and engagement suggestions using LLMs.

**Interface**:
```typescript
interface BedrockService {
  generateSummary(text: string, language: string): Promise<string>;
  generateCaptions(text: string, platform: string): Promise<string>;
  generateHashtags(text: string, count: number): Promise<Array<{tag: string, score: number}>>;
  generateReelScript(text: string): Promise<ReelScript>;
  generateEngagementSuggestions(text: string, platform: string): Promise<EngagementSuggestions>;
}

interface ReelScript {
  duration: number;
  hook: string;
  mainContent: string;
  callToAction: string;
  timings: Array<{segment: string, startTime: number, endTime: number}>;
}

interface EngagementSuggestions {
  optimalPostingTimes: string[];
  titleVariations: string[];
  thumbnailConcepts: string[];
  callToActionPhrases: string[];
  engagementScore: number;
}
```

**Behavior**:
- Uses Claude 3 or similar model via Bedrock API
- Implements prompt templates for each generation task
- Enforces character limits for platform-specific captions
- Filters inappropriate hashtags using blocklist
- Returns structured outputs

### Comprehend Integration

**Responsibility**: Perform sentiment analysis on content.

**Interface**:
```typescript
interface ComprehendService {
  analyzeSentiment(text: string, language: string): Promise<SentimentResult>;
}

interface SentimentResult {
  sentiment: 'POSITIVE' | 'NEGATIVE' | 'NEUTRAL' | 'MIXED';
  confidence: number;
  keyPhrases: string[];
}
```

**Behavior**:
- Calls Amazon Comprehend DetectSentiment API
- Extracts key phrases using DetectKeyPhrases API
- Supports English and regional languages
- Returns sentiment classification with confidence score

### Translate Integration

**Responsibility**: Translate content into multiple Indian regional languages.

**Interface**:
```typescript
interface TranslateService {
  translateText(text: string, sourceLanguage: string, targetLanguages: string[]): Promise<Record<string, string>>;
}
```

**Behavior**:
- Calls Amazon Translate for each target language
- Supports Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi
- Processes translations in parallel
- Returns map of language code to translated text
- Continues processing if individual translations fail

### Status Lambda

**Responsibility**: Provide processing status for content items.

**Interface**:
```typescript
interface StatusRequest {
  contentId: string;
}

interface StatusResponse {
  contentId: string;
  status: 'pending' | 'processing' | 'completed' | 'failed';
  progress?: number;
  estimatedCompletion?: number;
  error?: string;
}

function getStatus(request: StatusRequest): Promise<StatusResponse>
```

**Behavior**:
- Queries DynamoDB for content metadata
- Returns current processing status
- Includes error message if status is "failed"
- Returns 404 if content ID not found

### Results Lambda

**Responsibility**: Retrieve all generated outputs for completed content.

**Interface**:
```typescript
interface ResultsRequest {
  contentId: string;
}

interface ResultsResponse {
  contentId: string;
  summary: string;
  captions: Record<string, string>;
  hashtags: Array<{tag: string, score: number}>;
  reelScript: ReelScript;
  sentiment: SentimentResult;
  translations: Record<string, string>;
  engagementSuggestions: EngagementSuggestions;
  metadata: ContentMetadata;
}

function getResults(request: ResultsRequest): Promise<ResultsResponse>
```

**Behavior**:
- Queries DynamoDB for all results
- Returns 404 if content not found
- Returns 202 if processing not complete
- Returns complete results as JSON

### Delete Lambda

**Responsibility**: Remove content and all associated data.

**Interface**:
```typescript
interface DeleteRequest {
  contentId: string;
  userId: string;
}

interface DeleteResponse {
  contentId: string;
  deleted: boolean;
}

function deleteContent(request: DeleteRequest): Promise<DeleteResponse>
```

**Behavior**:
- Verifies user owns the content
- Deletes S3 object
- Deletes DynamoDB record
- Returns confirmation
- Idempotent (returns success even if already deleted)

## Data Models

### DynamoDB Schema

**Table Name**: `ContentGenie-Content`

**Partition Key**: `contentId` (String)

**Attributes**:
```typescript
interface ContentRecord {
  contentId: string;              // Partition key
  userId: string;                 // GSI partition key
  status: 'pending' | 'processing' | 'completed' | 'failed';
  contentType: 'video' | 'text';
  fileName: string;
  fileSize: number;
  s3Bucket: string;
  s3Key: string;
  uploadedAt: number;             // Unix timestamp
  processedAt?: number;           // Unix timestamp
  expiresAt: number;              // TTL for auto-deletion
  
  // Transcription
  transcript?: string;
  transcriptSegments?: Array<{
    text: string;
    startTime: number;
    endTime: number;
  }>;
  
  // AI outputs
  summary?: string;
  captions?: Record<string, string>;
  hashtags?: Array<{tag: string, score: number}>;
  reelScript?: ReelScript;
  sentiment?: SentimentResult;
  translations?: Record<string, string>;
  engagementSuggestions?: EngagementSuggestions;
  
  // Error tracking
  error?: string;
  retryCount?: number;
  
  // Metadata
  metadata?: Record<string, string>;
}
```

**Global Secondary Index**: `userId-uploadedAt-index`
- Partition key: `userId`
- Sort key: `uploadedAt`
- Purpose: Query all content for a user

**TTL Attribute**: `expiresAt` - Automatically delete records after retention period

### S3 Structure

**Bucket Name**: `contentgenie-content-{region}-{accountId}`

**Key Structure**:
- Uploaded content: `uploads/{userId}/{contentId}/{fileName}`
- Transcripts: `transcripts/{contentId}.json`

**Encryption**: AES-256 server-side encryption enabled

**Lifecycle Policy**: Delete objects after 90 days (configurable per user)

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Upload Completeness
*For any* valid video or text file within size limits, uploading should return a unique content ID, store the file in S3, and record complete metadata (timestamp, file size, content type) in DynamoDB.
**Validates: Requirements 1.1, 1.2, 1.6**

### Property 2: Upload Size Validation
*For any* file exceeding size limits (>5GB for video, >10MB for text), the upload should be rejected with a descriptive error message.
**Validates: Requirements 1.5**

### Property 3: Transcription Produces Text
*For any* video file with detectable audio, transcription should produce a non-empty transcript with timestamped segments.
**Validates: Requirements 2.1, 2.5**

### Property 4: Transcription Language Support
*For any* video with audio in English or any of the 9 supported regional languages, transcription should successfully process and return a transcript.
**Validates: Requirements 2.2**

### Property 5: Transcription Persistence
*For any* completed transcription, querying DynamoDB with the content ID should return the transcript with all segments and timestamps.
**Validates: Requirements 2.3**

### Property 6: Summary Length Bounds
*For any* text or transcript input, the generated summary should contain between 50 and 200 words.
**Validates: Requirements 3.1**

### Property 7: Summary Language Consistency
*For any* input text in a given language, the generated summary should be in the same language as the input.
**Validates: Requirements 3.2**

### Property 8: Summary Persistence
*For any* completed summarization, querying DynamoDB with the content ID should return the summary.
**Validates: Requirements 3.3**

### Property 9: Platform Caption Completeness
*For any* content processing request, captions should be generated for all four platforms (YouTube, Instagram, LinkedIn, Twitter).
**Validates: Requirements 4.1**

### Property 10: Platform Caption Length Limits
*For any* generated captions, YouTube captions should be ≤5000 characters, Instagram ≤2200 characters, LinkedIn ≤3000 characters, and Twitter ≤280 characters.
**Validates: Requirements 4.2, 4.3, 4.4, 4.5**

### Property 11: Caption Persistence
*For any* completed caption generation, querying DynamoDB with the content ID should return all platform-specific captions.
**Validates: Requirements 4.7**

### Property 12: Hashtag Count Bounds
*For any* content processing, the number of generated hashtags should be between 5 and 30.
**Validates: Requirements 5.1**

### Property 13: Hashtag Ranking Order
*For any* generated hashtag list, hashtags should be ordered by relevance score in descending order.
**Validates: Requirements 5.2**

### Property 14: Hashtag Filtering
*For any* generated hashtag list, no hashtag should appear in the inappropriate/banned hashtag blocklist.
**Validates: Requirements 5.4**

### Property 15: Hashtag Persistence
*For any* completed hashtag generation, querying DynamoDB with the content ID should return all hashtags with their relevance scores.
**Validates: Requirements 5.5**

### Property 16: Reel Script Duration Bounds
*For any* generated reel script, the total duration should be between 30 and 90 seconds.
**Validates: Requirements 6.1**

### Property 17: Reel Script Structure
*For any* generated reel script, it should contain hook, mainContent, and callToAction sections, and each timing segment should have startTime and endTime fields.
**Validates: Requirements 6.3, 6.4**

### Property 18: Reel Script Persistence
*For any* completed reel script generation, querying DynamoDB with the content ID should return the complete script with all sections and timings.
**Validates: Requirements 6.5**

### Property 19: Sentiment Classification Validity
*For any* sentiment analysis result, the sentiment should be one of: POSITIVE, NEGATIVE, NEUTRAL, or MIXED.
**Validates: Requirements 7.1**

### Property 20: Sentiment Confidence Bounds
*For any* sentiment analysis result, the confidence score should be between 0 and 1 (inclusive).
**Validates: Requirements 7.2**

### Property 21: Sentiment Key Phrases Present
*For any* sentiment analysis result, the result should include a non-empty list of key phrases.
**Validates: Requirements 7.3**

### Property 22: Sentiment Persistence
*For any* completed sentiment analysis, querying DynamoDB with the content ID should return the sentiment classification, confidence score, and key phrases.
**Validates: Requirements 7.4**

### Property 23: Sentiment Language Support
*For any* text in English or any of the 9 supported regional languages, sentiment analysis should successfully process and return results.
**Validates: Requirements 7.5**

### Property 24: Translation Completeness
*For any* translation request, translations should be generated for all 9 target languages (Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi).
**Validates: Requirements 8.1**

### Property 25: Translation Structure Preservation
*For any* text with line breaks or paragraph structure, the translated text should preserve the same number of line breaks and structural elements.
**Validates: Requirements 8.2**

### Property 26: Translation Persistence
*For any* completed translation, querying DynamoDB with the content ID should return translations for all target languages.
**Validates: Requirements 8.4**

### Property 27: Translation Partial Failure Resilience
*For any* translation request where one language fails, the remaining languages should still be processed and stored successfully.
**Validates: Requirements 8.5**

### Property 28: Engagement Suggestions Completeness
*For any* processed content, engagement suggestions should include posting times, content improvements (title variations, thumbnail concepts, call-to-action phrases), and audience targeting information.
**Validates: Requirements 9.1, 9.2, 9.3**

### Property 29: Engagement Score Bounds
*For any* engagement analysis result, the engagement score should be between 0 and 100 (inclusive).
**Validates: Requirements 9.4**

### Property 30: Engagement Suggestions Persistence
*For any* completed engagement analysis, querying DynamoDB with the content ID should return all suggestions and the engagement score.
**Validates: Requirements 9.5**

### Property 31: Authentication Enforcement
*For any* API request without valid authentication credentials (API key or OAuth token), the request should be rejected with a 401 Unauthorized error.
**Validates: Requirements 10.1, 10.2**

### Property 32: Request Routing
*For any* authenticated request to a valid endpoint, the request should be routed to the correct Lambda function based on the endpoint path.
**Validates: Requirements 10.3**

### Property 33: Rate Limiting Enforcement
*For any* user making more than 100 requests within a 60-second window, subsequent requests should be rejected with a 429 Too Many Requests error.
**Validates: Requirements 10.4, 10.5**

### Property 34: Request Logging
*For any* API request (successful or failed), a log entry should be created containing timestamp, user identifier, and endpoint information.
**Validates: Requirements 10.6**

### Property 35: Asynchronous Processing for Long Operations
*For any* processing operation that takes longer than 5 seconds, the Lambda function should process it asynchronously and return immediately with a processing status.
**Validates: Requirements 10.7**

### Property 36: Status Response Validity
*For any* status query, the response should contain one of four valid statuses: pending, processing, completed, or failed.
**Validates: Requirements 11.1**

### Property 37: Completed Results Completeness
*For any* content with status "completed", retrieving results should return all generated outputs: summary, captions for all platforms, hashtags, reel script, sentiment analysis, translations, and engagement suggestions.
**Validates: Requirements 11.2**

### Property 38: Status Code Correctness
*For any* results request, if processing is incomplete the response should be 202 Accepted, if content doesn't exist the response should be 404 Not Found, and if completed the response should be 200 OK.
**Validates: Requirements 11.4, 11.5**

### Property 39: Results Format Validity
*For any* successful results response, the response body should be valid JSON that can be parsed without errors.
**Validates: Requirements 11.6**

### Property 40: Error Logging Completeness
*For any* Lambda function error, a log entry should be created containing the error message, request details, and stack trace.
**Validates: Requirements 12.1**

### Property 41: Retry with Exponential Backoff
*For any* downstream service failure, the Lambda function should retry the operation up to 3 times with exponentially increasing delays between attempts.
**Validates: Requirements 12.2**

### Property 42: Failed Processing State Update
*For any* processing that exhausts all retry attempts, the content status should be updated to "failed" and the error message should be stored in DynamoDB.
**Validates: Requirements 12.3**

### Property 43: Original Content Preservation on Failure
*For any* content that fails processing, the original uploaded file should remain accessible in S3.
**Validates: Requirements 12.4**

### Property 44: Error Message Safety
*For any* error response returned to clients, the error message should not contain internal system details such as stack traces, database connection strings, or AWS resource identifiers.
**Validates: Requirements 12.5**

## Error Handling

### Error Categories

1. **Client Errors (4xx)**:
   - 400 Bad Request: Invalid input format, missing required fields
   - 401 Unauthorized: Missing or invalid authentication credentials
   - 404 Not Found: Content ID does not exist
   - 413 Payload Too Large: File exceeds size limits
   - 429 Too Many Requests: Rate limit exceeded

2. **Server Errors (5xx)**:
   - 500 Internal Server Error: Unexpected Lambda function errors
   - 502 Bad Gateway: Downstream service (Bedrock, Transcribe, etc.) unavailable
   - 503 Service Unavailable: System overloaded, request queued
   - 504 Gateway Timeout: Processing exceeded timeout limits

### Error Response Format

All error responses follow a consistent JSON structure:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error description",
    "contentId": "uuid-if-applicable",
    "timestamp": 1234567890
  }
}
```

### Retry Strategy

**Exponential Backoff Configuration**:
- Initial delay: 100ms
- Maximum delay: 10 seconds
- Backoff multiplier: 2
- Maximum retry attempts: 3
- Jitter: ±25% random variation

**Retryable Errors**:
- Network timeouts
- 5xx errors from downstream services
- Throttling errors from AWS services
- Transient DynamoDB errors

**Non-Retryable Errors**:
- 4xx client errors (except 429)
- Invalid input validation errors
- Authentication failures
- Content not found errors

### Circuit Breaker Pattern

For downstream service calls (Bedrock, Transcribe, Comprehend, Translate):
- **Failure threshold**: 5 consecutive failures
- **Timeout**: 30 seconds
- **Reset timeout**: 60 seconds
- **Half-open state**: Allow 1 test request after reset timeout

### Graceful Degradation

When optional services fail:
- **Hashtag generation fails**: Return content without hashtags, log warning
- **Translation fails for specific language**: Return translations for successful languages only
- **Engagement suggestions fail**: Return other outputs, mark suggestions as unavailable
- **Sentiment analysis fails**: Return other outputs, mark sentiment as unavailable

Core services (upload, transcription, summarization, caption generation) are required and will fail the entire processing if they fail after retries.

## Testing Strategy

### Dual Testing Approach

ContentGenie AI requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific example inputs with known expected outputs
- Edge cases: empty files, maximum size files, videos without audio
- Error conditions: invalid authentication, missing parameters, malformed requests
- Integration between Lambda functions and AWS services
- Mock AWS service responses for deterministic testing

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random content of various sizes and types
- Test properties hold for 100+ randomized inputs per test
- Validate invariants that should always be true
- Catch edge cases that manual test cases might miss

Both approaches are complementary and necessary:
- Unit tests catch concrete bugs in specific scenarios
- Property tests verify general correctness across the input space
- Together they provide confidence in system behavior

### Property-Based Testing Configuration

**Testing Library**: Use `fast-check` for TypeScript/JavaScript Lambda functions

**Test Configuration**:
- Minimum 100 iterations per property test
- Seed randomization for reproducibility
- Shrinking enabled to find minimal failing examples

**Test Tagging**: Each property test must reference its design document property:
```typescript
// Feature: content-genie-ai, Property 1: Upload Completeness
test('upload stores file and returns ID with metadata', async () => {
  await fc.assert(
    fc.asyncProperty(
      fc.record({
        contentType: fc.constantFrom('video', 'text'),
        fileName: fc.string(),
        fileSize: fc.integer({ min: 1, max: 5_000_000_000 })
      }),
      async (input) => {
        // Test implementation
      }
    ),
    { numRuns: 100 }
  );
});
```

### Test Organization

**Unit Tests**:
```
tests/
  unit/
    upload.test.ts
    transcribe.test.ts
    process.test.ts
    status.test.ts
    results.test.ts
    delete.test.ts
```

**Property Tests**:
```
tests/
  properties/
    upload-properties.test.ts
    transcription-properties.test.ts
    ai-generation-properties.test.ts
    api-properties.test.ts
    error-handling-properties.test.ts
```

### Integration Testing

**AWS Service Mocking**: Use `aws-sdk-mock` to mock AWS service calls
- Mock S3 putObject, getObject, deleteObject
- Mock DynamoDB putItem, getItem, query, deleteItem
- Mock Transcribe startTranscriptionJob, getTranscriptionJob
- Mock Bedrock invokeModel
- Mock Comprehend detectSentiment, detectKeyPhrases
- Mock Translate translateText

**End-to-End Flow Tests**:
1. Upload → Transcribe → Process → Results (video flow)
2. Upload → Process → Results (text flow)
3. Upload → Process → Delete (cleanup flow)
4. Upload → Failure → Retry → Success (resilience flow)

### Performance Testing

While performance requirements (Requirement 14) are not unit-testable, we should:
- Monitor Lambda execution times in CloudWatch
- Set up alarms for processing times exceeding thresholds
- Load test API Gateway with realistic traffic patterns
- Measure end-to-end latency for typical content sizes

### Test Coverage Goals

- **Line coverage**: Minimum 80%
- **Branch coverage**: Minimum 75%
- **Property test coverage**: All 44 correctness properties implemented
- **Critical path coverage**: 100% (upload, process, retrieve flows)
