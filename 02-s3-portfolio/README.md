# 02 — Static Portfolio / Learning Journal on Amazon S3

**Status:** Complete — validated by learner; bucket deleted

## Goal

Deploy this static portfolio to an Amazon S3 website endpoint. The site demonstrates a basic public web workload and records learning in a format suitable for a portfolio.

## Architecture

```text
Browser ──HTTPS*──> Amazon S3 bucket ──> index.html + styles.css
```

\* The S3 **website endpoint** used in this first exercise is HTTP-only. We will improve delivery, HTTPS, caching, and custom-domain support with CloudFront in project 21.

## Design decisions

| Decision | Choice for this project | Why |
| --- | --- | --- |
| Hosting | S3 static website hosting | Durable, simple, serverless, and low cost for static assets. |
| Public access | Public read access only to website objects | Browsers need to retrieve the published assets; no write/list permission is public. |
| Dynamic backend | None | The portfolio is static. Adding compute or a database now would add cost and operations without user value. |
| HTTPS | Deferred to CloudFront project | An S3 website endpoint alone does not support HTTPS. |
| Naming | Globally unique bucket name | S3 bucket names are global across AWS accounts. |

## Cost assessment

**Expected cost:** near-zero for this two-file site, provided it has negligible traffic and you stay within the student account's eligible/free allocations.

**Potential charge sources:** S3 storage, requests, and data transfer. They are normally very small for this exercise, but student-account credit rules and free allocations vary. This is not a promise of zero cost.

**Before deploying:** check the learner portal for remaining credits and confirm that Amazon S3 is available. Do not proceed if the console shows a charge, Marketplace prompt, or account restriction you do not understand.

## Implementation steps

1. Pick a globally unique, lowercase bucket name, for example `YOUR-NAME-sa-learning-portfolio-UNIQUE-SUFFIX`.
2. In the chosen AWS Region, create the bucket. Keep **ACLs disabled** (Bucket owner enforced).
3. Upload `index.html` and `styles.css` from this directory to the bucket root.
4. In **Properties → Static website hosting**, enable hosting, choose **Host a static website**, and set the index document to `index.html`.
5. In **Permissions**, turn off *Block all public access* for this bucket only after acknowledging that this is an intentionally public website.
6. Add this bucket policy, replacing `BUCKET_NAME` exactly. Do not add write or list permissions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForWebsiteAssets",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET_NAME/*"
    }
  ]
}
```

7. Open the **Bucket website endpoint** from the static-hosting panel and test it in an incognito/private browser window.
8. Record the endpoint below. Do not record account IDs or credentials.

## Validation checklist

- [x] `index.html` and `styles.css` were uploaded to the bucket root.
- [x] Static website hosting was enabled with `index.html` as the index document.
- [x] The website endpoint rendered correctly in a private browser window.
- [x] Direct access to the CSS asset succeeded.
- [x] The bucket policy granted only `s3:GetObject` to the public.
- [x] No public S3 write, delete, or list permission was granted.
- [x] Website endpoint was validated privately; the bucket was then deleted.

## Evidence to capture

- Bucket name (optional; omit it if it identifies you).
- Website endpoint.
- Screenshot of the rendered public page with sensitive browser/account information excluded.
- The final bucket policy with any identifying bucket name redacted if shared publicly.

## Cleanup

**Lowest-risk option:** after validation and screenshots, empty the bucket and delete it in the same session. The site files remain in this repository and can be redeployed for project 21.

If you choose to keep it, it continues to incur any applicable storage/request charges. Check the learner portal after the session. To stop all S3 storage charges later, empty the bucket before deleting it.

## Learning capture

Complete this after validation:

### Practical experience gained

- Deployed a two-asset static portfolio from an S3 bucket in `ap-south-1`.
- Enabled static website hosting, set an index document, and validated the public endpoint in a private browser session.
- Applied a resource policy that allowed public object reads only, then removed all objects and deleted the bucket after evidence capture.

### Solutions architect concepts

- **Workload fit:** S3 is a strong fit for static HTML, CSS, JavaScript, and media because it provides durable object storage without server management. It does not run server-side code or replace a dynamic application backend.
- **Security boundary:** public users require `s3:GetObject` to load published website assets. They do not need—and must never receive—public write, delete, or list permissions.
- **Delivery trade-off:** the S3 website endpoint is HTTP-only. CloudFront will later provide HTTPS, edge caching, a custom-domain path, and a tighter production delivery design.
- **Cost discipline:** a short-lived deployment can validate the architecture while avoiding idle storage and request charges in a credit-limited account.

### Interview framing

> I used S3 static website hosting for a portfolio because the workload contained only static assets, so server capacity and a database would add unnecessary cost and operations. I exposed only object-read access for the published assets, validated the endpoint independently, and removed the resources after testing to control spend. For a production version, I would place CloudFront in front of a private S3 origin for HTTPS, caching, and stronger origin access control.
