# Issue #918 - RAG Ingestion and Removal Documentation: Blocker Report



## 1. Objective



This report records the repository inspection and verification findings for GitHub Issue #918, which requires documentation of FastAPI RAG ingestion and course-material removal endpoints.



## 2. Inspection Summary



The current FastAPI application was inspected, including:



- `ai_service/backend/api/v1/router.py`

- `ai_service/backend/api/v1/endpoints/`

- Relevant RAG configuration and service authentication modules.



The following findings were identified in the inspected repository version.



## 3. Existing Functionality



### 3.1 Service Authentication



The `verify_service_key` dependency in `service_auth.py` validates the `x-service-key` header against the configured `AI_SERVICE_KEY`.



The inspected implementation returns:



- `503` when the service key is not configured.

- `401` when the supplied key is missing or invalid.



### 3.2 Chunk Preview Endpoint



The application currently exposes:



`POST /chunk-text`



This endpoint is protected by service-key authentication and provides stateless text chunking.



It does not persist documents or generate embeddings.



### 3.3 RAG Foundations



The repository contains foundational RAG components, including:



- RAG configuration and validation.

- Text extraction utilities.

- PDF extraction utilities.

- Embedding provider implementation.

- PostgreSQL pgvector extension migration.



These components are not equivalent to registered ingestion and removal API endpoints.



## 4. Missing Functionality



During inspection, the following required functionality was not found in the inspected FastAPI application:



1\. Document and file ingestion API routes.

2\. Multipart document upload endpoint.

3\. Document embedding and vector-store persistence workflow exposed through ingestion routes.

4\. Course-material removal API routes.



## 5. OpenAPI Verification



Full OpenAPI generation could not be completed in the inspected environment because the required Python dependencies were unavailable.



Errors encountered included missing `fastapi` and `cloudinary` packages.



Therefore, generated OpenAPI verification remains pending.



## 6. Impact on Issue #918



The issue requires every RAG ingestion and removal route, request schema, response, authentication requirement, payload limit, idempotency behavior, and retry behavior to be documented accurately.



Since the required endpoint implementations were not present in the inspected repository version, these acceptance criteria could not be completed or verified.



## 7. Conclusion and Next Steps



Phase 1 (Inspect) and Phase 2 (Verify) were completed.



Documentation of the missing endpoints was intentionally not fabricated.



The next steps are:



1\. Merge the required ingestion and removal endpoint implementations.

2\. Install the required backend dependencies.

3\. Generate and inspect the FastAPI OpenAPI specification.

4\. Complete the endpoint documentation after verifying the implementation.



**Status:** Blocked by pending endpoint implementation and OpenAPI verification dependencies.



**Related issue:** #918
