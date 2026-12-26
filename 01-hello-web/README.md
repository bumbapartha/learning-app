# 01: Hello World on Amazon S3

A one-page website, put online from an S3 bucket. The page is ready. **Your work is to create the S3 bucket with Terraform.** There is no Terraform code here on purpose.

## Words to know

| Word | Meaning |
|---|---|
| S3 | Amazon's file storage service |
| Bucket | A named container for files in S3 |
| Object | A file stored in a bucket |
| Bucket policy | Rules, written in JSON, for who can do what with the bucket |
| Static website | Files sent to the browser as they are, with no server code |

## Part 1: Run it on the Mac

1. Open the `learning-app` folder in VS Code.
2. In the terminal, run:

   ```bash
   open 01-hello-web/index.html
   ```

You should see "Hello World" and "Version 1" in the browser.

## Part 2: Save it to GitHub

In GitHub Desktop, commit with the message `Add hello world page`, then click **Push origin** (or **Publish branch**).

## Part 3: Your Terraform task

### Before you start

- An AWS account, with Terraform and the AWS CLI installed on the Mac
- The AWS CLI signed in to that account. Never write AWS keys in your code

### What your Terraform must create

Work in a new folder, `01-hello-web/terraform`. Use a new bucket made only for this exercise, because everything in it will be public.

- [ ] The AWS provider, set to the London region, `eu-west-2`
- [ ] A bucket with a unique, lower-case name
- [ ] Static website hosting, with `index.html` as the index document
- [ ] Block public access turned off, for this bucket only
- [ ] A bucket policy that lets anyone read the files, and do nothing else
- [ ] `index.html` uploaded, with the content type `text/html`
- [ ] The website address shown as an output

Add one item at a time, and read the plan before you apply it. After the hosting and upload steps, open the address before you allow public access. A **403 Forbidden** is expected, because buckets are private by default.

### The policy your code should produce

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

### It is finished when

- The website address shows Hello World
- Running the plan again reports no changes

Do not commit the `.terraform` folder or any `.tfstate` file. Add them to a `.gitignore` first, because this repository is public. Do commit `.terraform.lock.hcl`.

## Part 4: Release a change

1. Change `Version 1` to `Version 2` in `index.html`.
2. Apply your Terraform again, and refresh the page. If the plan shows no changes, find out how Terraform can notice that a file's content has changed.
3. Commit and push the change.

## If something goes wrong

| You see | Likely cause |
|---|---|
| 403 Forbidden after adding the policy | Wrong bucket name in the policy, or `/*` is missing |
| 404 Not Found, `NoSuchKey` | `index.html` is inside a folder in the bucket, or its name is different |
| The page does not open at all | The browser changed the address to `https://`. S3 website addresses only support `http://` |
| "Access denied" when applying the policy | Block public access is still on, or Terraform tried to add the policy before turning it off |
| The browser downloads the page instead of showing it | The content type is not `text/html` |

## Clean up

When you have finished, destroy everything with Terraform. This removes the public page and stops any storage charges.

## Questions an interviewer may ask

- Why did the page give 403 before the policy was added?
- Why does the policy allow only `s3:GetObject`?
- How would you do this in production? (Keep the bucket private and put CloudFront in front of it, which also gives you HTTPS.)
