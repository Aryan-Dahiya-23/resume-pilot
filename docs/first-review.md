# Verify a resume review

Run `npm test` from the project root to check the review logic in [the test suite](../tests/review-pipeline.test.mjs). To verify storage, event delivery and model access together, use the following walkthrough.

## Follow one upload

1. Start `npm run dev` on port 3000 and `npm run inngest:dev` in another terminal. Check the [local Inngest dashboard](http://localhost:8288) for the app registered at `/api/inngest`.
2. Sign in with a Clerk development account. Upload a small, text-based PDF or DOCX with fictional details. The review sends extracted content to DeepSeek.
3. In the browser Network panel, inspect `POST /api/resumes/upload`. The multipart field is `file`. The handler also reads `roleTarget` and `targetLevel`. Match the returned resume ID to the `resume/uploaded` event in Inngest.
4. Open the function run. It loads the record, sets `PARSING`, downloads and parses the file, then sets `REVIEWING` before calling the model. After the save step succeeds, refresh the dashboard and open the review.

## Find the first failing step

| Symptom | Check |
| --- | --- |
| Upload returns 401 or 400 | Sign in again for 401. For 400, check the file field, PDF or DOCX MIME type and 5 MB limit. |
| Storage request fails | Compare the Supabase project URL, service role key and private bucket name. Keep the key server-side. |
| Record exists but no run appears | Check the upload response for a queue failure. Confirm `INNGEST_DEV=1` and restart Next.js after changing the environment. |
| Parsing fails | Try a document with selectable text and verify the object exists in the configured bucket. |
| Review fails | Inspect the DeepSeek step and check server credentials before retrying. |

Trace the flow through the [upload handler](../app/api/resumes/upload/route.ts), [storage adapter](../lib/supabase-storage.ts) and [review worker](../lib/inngest/functions/process-resume.ts).
