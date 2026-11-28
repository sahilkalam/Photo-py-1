# Photo Metadata Extractor

## Deploy on Render

1. Push all files in this folder to a GitHub repository.
2. In Render, create **New + -> Web Service** and connect the repository.
3. Choose **Docker** as the runtime/environment.
4. Keep the Dockerfile path as `./Dockerfile`.
5. Deploy.

Render supplies the `PORT` environment variable. The Dockerfile starts
Gunicorn on `0.0.0.0:$PORT`.

## Files

- `Photo_Metadata_Extractor.py` — Flask application
- `requirements.txt` — Python dependencies
- `Dockerfile` — installs Python dependencies and ExifTool

## Important

Uploaded images are sent to the Render server for processing. The app
temporarily writes each image to disk and deletes that temporary file
after processing. Metadata can include GPS coordinates and device details;
only upload images you are allowed to inspect.
