# Deploying my portfolio with AWS CodePipeline

I built this static portfolio in Module 03 of my AWS Cloud & DevOps internship at Codomax Digital Solutions. In Module 06, I connected the GitHub repository to Amazon S3 through AWS CodePipeline in US East (Ohio).

[View the portfolio](http://emmanuel-agyei-s3-portfolio-4821.s3-website.us-east-2.amazonaws.com/)

## Deployment workflow

1. I commit changes to `index.html` or `styles.css` on `main`.
2. The GitHub App connection supplies the repository revision to the Source stage of `aws-devops-cicds`.
3. The Deploy stage extracts `SourceArtifact` into the S3 website bucket.

## What I tested

| Commit | Change | Source | Deploy |
| --- | --- | --- | --- |
| [c9e6629d](https://github.com/kwabenaagyei21/aws-devops-cicd/commit/c9e6629d) | Added the portfolio files | Passed | Passed |
| [fbb66de6](https://github.com/kwabenaagyei21/aws-devops-cicd/commit/fbb66de6) | Updated the About this site description for Module 06 | Passed | Passed |

To verify a new deployment, compare the latest GitHub commit ID with the revision in both pipeline stages. Refresh the portfolio and check the changed text.

## Troubleshooting

The original Commands action failed with “Account limit exceeded.” The applied CodeBuild quota for Linux/Small builds in Ohio was zero. I requested an increase and removed the optional Build stage because the portfolio uses plain HTML and CSS. The current pipeline deploys the source directly without automated validation.

## Local preview

Keep `index.html` and `styles.css` in the same directory and open `index.html` in a browser.
