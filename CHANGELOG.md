# Changelog

## [1.7.0] - 2026-11-30

### Changed

- A job with a `callback_url` needs an enabled Callback Secret. The request is rejected with `400` when the Partner has no enabled Callback Secret, or when `callback_secret_id` names a Callback Secret that is unknown or disabled. When `callback_secret_id` is left out, SASHA uses the oldest enabled Callback Secret.
- `ListJobs` and `GET /jobs` return the Partner's recent jobs one page at a time, newest first: 50 per page by default and at most 100. A client that read every job from one call must follow `next_page_token`.
- The Callback Secret is documented as a 64-character hex string whose 32 decoded bytes are the HMAC key, with a corrected signature example.
- Basic authentication on `/oauth/token`: the Client ID and Client Secret are not URL-encoded.
- `GetJob` and `ListJobs` are marked `NO_SIDE_EFFECTS`. Generated clients may send them as reads (Connect uses HTTP GET).
- The comments on `Record`, `RecordField`, `FieldValue` and `Guidance` say who receives which fields on a lookup, that custom field keys are case-sensitive, and the length limits on `byline` and `purchase_url`.
- Every RPC lists the error statuses it returns. An expired token is `UNAUTHENTICATED` with a `google.rpc.ErrorInfo` whose reason is `TOKEN_EXPIRED`.

### Added

- Video by URL: `EmbedSignatureFromURLRequest` and `LookupSignatureFromURLRequest` accept `video/mp4`, `video/quicktime` and `application/mxf` beside the image types. A protected video keeps the container of its input (MP4, MOV or MXF); a ProRes MOV input comes back as MOV with DNxHR video. Embedding and looking up with inline data stays image only.
- Video job errors on `Job.Error.Code`: `CODE_MEDIA_LOAD_FAILED`, `CODE_MEDIA_TOO_LARGE`, `CODE_MEDIA_TOO_LONG` and `CODE_UNSUPPORTED_MEDIA_FORMAT`. Image jobs keep their `CODE_IMAGE_*` codes.
- `Job.Warning` and `warnings` on `Job`: what a completed embed job left out of the result without failing. The codes are `CODE_STREAM_NOT_PRESERVED` and `CODE_FRAME_COUNT_DIFFERS`.
- `page_size` and `page_token` on `ListJobs`, `next_page_token` in its response, and the `PAGE_TOKEN_INVALID` reason.
- A top-level `reason` on `ErrorResponse`. `MEDIA_STAGING_FULL` comes with a `503` and a `Retry-After` header on Embed Signature and Lookup Signature; no job was created, so the request can be sent again.
- The `OUT_OF_RANGE` field violation reason.
- The REST spec declares every status the server sends: `409` on `DELETE /signature/{signature_id}/record` for a revoked signature, `413`, `429` for video jobs at capacity, `500` and `503` on every operation, and every `/oauth/token` status with its `error` code, including `server_error` and `request_id` on its error body.
- Every operation in the REST spec names the RPCs that serve it in `x-sasha-rpcs`.

## [1.4.0] - 2026-09-03

### Added

- The Signature Record surface: `GET`, `PUT` and `PATCH` on `/signature/{signature_id}/record`, letting a Partner read and update the Record attached to a Signature. A Record carries `custom_fields` (creator-defined display metadata), share-state and distribution fields, and optional `licensee` / `asset_source_id` fields.
- Optimistic concurrency on Record writes via `ETag` / `If-Match`, and a machine-readable validation-error contract that names the offending field and a closed `reason` code instead of only a free-text message.
- A lookup job result may now include `guidance` (a coarse verdict on how to treat the matched content) and the disclosed `record`, when the caller is entitled to it.

## [1.0.0] - 2025-XX-XX

### Added

- Initial release

[1.7.0]: https://github.com/Sasha-ApS/apis/releases/tag/v1.7.0
[1.4.0]: https://github.com/Sasha-ApS/apis/releases/tag/v1.4.0
[1.0.0]: https://github.com/Sasha-ApS/apis/releases/tag/v1.0.0
