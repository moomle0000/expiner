# files

## Backend paths
- Interface: `src/interfaces/files.interface.ts` — `File { _id?, filename, originalName, path, size, mimetype, shortUrl, downloads, views, fileType, extension, createdAt?, updatedAt?, createdBy?, folder?, detectedMime?, detectedExt?, category? }`
- DTO: `src/dtos/files.ts` — `CreateFileDto` (class-validator, includes `fileType` enum + `extension` + optional `category`), `UpdateFileDto` (partial)
- Model: `src/models/files.model.ts` — `FileModel` (collection `files`, `fileType` enum: image/document/video/audio/archive/executable/other, optional free-text `category` (indexed), `shortUrl` unique; compound unique on `createdBy`+`folder`+`filename` for new rows; **`toJSON` transform strips `path` + `__v` so responses never leak the server filesystem path**)
- Service: `src/services/file.service.ts` — `FileService` (typedi `@Service()`)
- Controller: `src/controllers/File.controller.ts` — `FileController` (typedi DI)
- Route: `src/routes/file.route.ts` — `FileRoute` (path `/`)

## Route map
```
GET    /api/files[?category=]       -> getFiles           (apiKeyAuth, owner-scoped; optional category query filter)
GET    /api/files/type/:type       -> getFilesByType     (apiKeyAuth, owner-scoped, validates enum)
GET    /api/files/:id.:ext?        -> getFileById        (public; no auth required; looks up by _id or shortUrl; streams inline)
GET    /api/files/:id              -> getFileById        (public; no auth required; streams inline)
POST   /api/files/upload           -> uploadFile         (apiKeyAuth, multer field 'file')
DELETE /api/files/:id              -> deleteFile         (apiKeyAuth, owner-scoped, removes from disk)
GET    /api/files/:id/download     -> downloadFile       (public; no auth required; increments downloads, sends attachment)
GET    /f/:shortUrl.:ext?          -> viewFile           (public; no auth required; increments views, streams inline)
GET    /f/:shortUrl                -> viewFile           (public; no auth required; increments views, streams inline)
GET    /f/:shortUrl/download       -> downloadFileByShortUrl (public; no auth required; increments downloads, sends attachment)
GET    /info/:shortUrl             -> getFileByShortUrl  (public; no auth required JSON metadata incl. publicUrl + shortUrlPath)
GET    /                            -> serves public/index.html
```

## Domain-specific rules
- **Auth:** `/api/files` (list), `/api/files/type/:type` (list by type), `POST /api/files/upload`, and `DELETE /api/files/:id` are gated by `apiKeyAuth` and scoped to `createdBy = req.user.id`. Single-file stream (`/api/files/:id[.:ext]`), single-file download (`/api/files/:id/download`), short-URL stream (`/f/:shortUrl[.:ext]`), short-URL download (`/f/:shortUrl/download`), and metadata (`/info/:shortUrl`) are **public** (no login or API key required).
- **Inline viewing in browser:** `isInlineSafe(mime)` in `@utils/fileCategory` returns `true` for all non-active-content MIME types (`image/*` except `image/svg+xml`, `video/*`, `audio/*`, `application/pdf`, `text/plain`, etc.), so images and files open directly in the browser when visited or embedded in HTML. Only active-content types (`text/html`, `image/svg+xml`, `application/xhtml+xml`, `application/xml`, `text/xml`, `application/javascript`, `text/javascript`) use `Content-Disposition: attachment`.
- **Storage path:** `uploads/<user.folderSlug>/<X-Folder header, sanitized>/<random8hex>.<ext>` — same convention as images.
- **Classification:** `categorize(ext)` from `@utils/fileCategory` populates `fileType` (image/document/video/audio/archive/executable/other). `fileType` was previously set client-side via `getFileType(mimetype)` in the controller — that helper is no longer used.
- **Short URL:** `crypto.randomBytes(6).toString('hex')` with collision-detection loop (in service, not controller).
- **View safety:** `viewFile` uses `isInlineSafe(mime)` to choose `inline` vs `attachment` Content-Disposition. SVG/HTML never inline.
- **Legacy `getFileType` helper:** removed from controller — the service now sets `fileType` from the sniffed/categorized result. Old clients uploading without `X-Folder` still work.
- **Stats:** `getFileStats(userId)` returns totalFiles/totalDownloads/totalViews + filesByType map, all filtered by `createdBy`.
- **Category:** optional user-assigned free-text label, read from `req.body.category` (multipart text field) on upload, trimmed; blank → stored as `null`. `GET /api/files?category=<label>` filters owner-scoped results by exact category match. Category is set on upload only — no edit endpoint.
- **Folder ownership check on upload:** a non-`anonymous` `X-Folder` must belong to the uploader's `FolderModel` (see `agents/workspace/AGENTS.md`), else `400`. `anonymous` is the always-allowed no-user fallback.
- **Path is hidden from responses:** `FileModel` `toJSON` transform deletes `path` (and `__v`). Controllers still read the document's `path` internally for `sendFile`/`download`/`unlink` — only serialized JSON omits it. Same transform applied to `ImageModel` (`src/models/image.model.ts`).
- **Disk delete:** controller `tryUnlink` swallows errors; best-effort cleanup. The DB record is removed even if the disk delete fails.

## Shared / reused pieces this domain depends on
- `@middlewares/apiKeyAuth.middleware.ts` — `apiKeyAuth`
- `@utils/multerConfig` — `upload.single('file')`
- `@utils/fileCategory` — `categorize`, `categoryFromMime`, `isInlineSafe`, `sanitizeFolder`
- `@utils/sniff` — `sniffFile(filePath)`
- `@exceptions/httpException` — `HttpException`
- `@interfaces/Multer` — `MulterRequest`
- `@interfaces/AuthRequest` — `AuthRequest`
- `src/app.ts` — route registration
- `agents/users/AGENTS.md` — User model (owns storage namespace)
- `agents/apikeys/AGENTS.md` — API-key auth flow
