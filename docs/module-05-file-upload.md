# Module 5 — File Upload API

## What Was Built
POST /api/upload endpoint that receives an image file,
validates it, and saves it to the uploads/ folder.

## Files Created
- src/middlewares/multer.js
- src/controllers/uploadController.js
- src/routes/upload.js
- Updated app.js to register the route

## How It Works
1. Request hits POST /api/upload
2. Multer middleware parses multipart/form-data
3. File is validated (JPEG, PNG, WebP only, max 5MB)
4. File saved to uploads/ with unique timestamp filename
5. Controller returns 201 with file metadata

## Key Decisions
- diskStorage over memoryStorage: saves to disk, not RAM
- Date.now() prefix: ensures unique filenames
- MIME type validation: rejects non-image files
- 5MB limit: prevents server overload

## Test Result
POST http://localhost:3000/api/upload
Body: form-data, key=image, value=post earbuds.webp
Response: 201 Created
{
  "success": true,
  "message": "Image uploaded successfully",
  "data": {
    "filename": "1781244197279-post earbuds.webp",
    "mimetype": "image/webp",
    "size": 6516
  }
}