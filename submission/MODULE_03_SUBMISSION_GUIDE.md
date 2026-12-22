# Module 03 — Amazon S3 & Cloud Storage
**Student:** GURUSUDHAN R

## Project summary
A responsive personal portfolio website has been prepared in a clean, professional light theme using HTML, CSS and JavaScript. Supporting S3 policy and CORS examples are included.

## Objective mapping
1. **Buckets, objects, permissions and storage classes:** conceptual notes are included in this guide.
2. **Create/configure S3 bucket:** pending actual AWS lab execution.
3. **Upload/manage files:** website assets are ready; actual S3 upload is pending.
4. **S3 access control:** a public-read policy template is supplied for learning only; actual access configuration is pending.
5. **Deploy static portfolio using S3:** website is ready; S3 hosting endpoint is pending.

## Concepts
- Bucket: a container for S3 objects in a Region; names are globally unique.
- Object: file plus metadata stored in a bucket.
- Key: unique object name/path, such as `index.html`.
- Permissions: IAM identity policies, bucket policies, access points and optional ACLs. Prefer IAM and bucket policies and keep ACLs disabled unless needed.
- Storage classes: S3 Standard for frequent access; Intelligent-Tiering for changing access; Standard-IA and One Zone-IA for infrequent access; Glacier Instant Retrieval, Flexible Retrieval and Deep Archive for archive use cases.

## Practical sequence (use only an authorized no-cost lab)
1. Confirm the environment permits S3 bucket creation and website hosting and check its limits.
2. Create a globally unique bucket in the lab-approved Region.
3. Upload `index.html`, `style.css` and `script.js` from `website/` to the bucket root.
4. Configure static website hosting with `index.html` as the index document if the lab supports it.
5. Keep Block Public Access enabled by default. Only use public website access in a disposable lab if the assignment explicitly requires it and the lab permits it. For production, prefer CloudFront with Origin Access Control and a private bucket.
6. If direct public website access is explicitly required, use a narrowly scoped `s3:GetObject` policy only for website objects. Never grant public write or delete access.
7. Test the S3 website endpoint and capture genuine screenshots.
8. Clean up resources according to the lab instructions.

## Evidence to capture
- [ ] Bucket name and Region
- [ ] Object list containing the three website files
- [ ] Static website hosting properties and index document
- [ ] Access-control settings
- [ ] Working S3 website endpoint
- [ ] GitHub repository with Module 03 files

## Links
GitHub repository: https://github.com/gurusudhan07-cell/portfolio-aws
Current GitHub Pages website: https://gurusudhan07-cell.github.io/portfolio-aws/

**Honesty note:** The current GitHub Pages URL is not an Amazon S3 endpoint. Do not claim S3 deployment until the S3 endpoint has been tested.
