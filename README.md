# How to setup mino s3 in local machine
1. download `minio.exe` for minio s3 from https://dl.min.io/server/minio/release/windows-amd64/. After download file can be show with other name like `minio.windows-amd64.RELEASE.2025-09-07T16-13-09Z.exe`. After download rename it with `minio.exe`
2. create `D:\minio` directory in D drive
3. Copy and paste downloaded minio.exe file in `D:\minio\minio.exe`
4. Create `D:\minio\data` directory
# How Run minio s3 in local machine
1. goto `D:\minio` by cmd
```
D:\>cd minio
```
2. Run the `minio.exe server D:\minio\data --console-address ":9001"` command
```
D:\minio>minio.exe server D:\minio\data --console-address ":9001"
INFO: Formatting 1st pool, 1 set(s), 1 drives per set.
INFO: WARNING: Host local has more than 0 drives of set. A host failure will result in data becoming unavailable.
MinIO Object Storage Server
Copyright: 2015-2026 MinIO, Inc.
License: GNU AGPLv3 - https://www.gnu.org/licenses/agpl-3.0.html
Version: RELEASE.2025-09-07T16-13-09Z (go1.24.6 windows/amd64)

API: http://10.120.235.62:9000  http://127.0.0.1:9000
   RootUser: minioadmin
   RootPass: minioadmin

WebUI: http://10.120.235.62:9001 http://127.0.0.1:9001
   RootUser: minioadmin
   RootPass: minioadmin

CLI: https://docs.min.io/community/minio-object-store/reference/minio-mc.html#quickstart
   $ mc alias set 'myminio' 'http://10.120.235.62:9000' 'minioadmin' 'minioadmin'

Docs: https://docs.min.io
WARN: Detected default credentials 'minioadmin:minioadmin', we recommend that you change these values with 'MINIO_ROOT_USER' and 'MINIO_ROOT_PASSWORD' environment variables
```
3. Default user id `minioadmin` and password is `minioadmin`
4. Open then `http://localhost:9001` in browser to create bucket
5. Use `http://localhost:9000` in source code
