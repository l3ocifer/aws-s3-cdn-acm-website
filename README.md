Website Creation Automation
This project automates the setup of a static website hosted on AWS using Terraform and Next.js. It sets up a git repo at ~/git/websites/<your-new-repo>, downloads this template and sets it as an upstream remote, sets up an s3 backend using python, and uses terraform to build AWS infrastructure including a s3 bucket for the website, OAC & Cloudfront distro, and route53 records; then it initializes a Next.js app, customizes it, and deploys it to AWS S3 and CloudFront.

## Prerequisites

- Python 3.6 or higher
- pip (Python package installer)
- Git
- AWS CLI
- Terraform
- Node.js and npm

The script will automatically create a virtual environment and install the required Python packages (requests and python-dotenv) if they are not already installed.

## Running the Script

1. Select the AWS account that holds the domain (for example `pie`).

2. Run the script (the `website` alias for `~/.scripts/.python-scripts/create-website.py`):

   ```bash
   website
   ```

3. Follow the prompts:
   - Enter the domain name (must be registered in AWS Route53)
   - Answer whether the GitHub mirror goes under an organization (default: no)
   - Type the Vaultwarden password if `FORGEJO_TOKEN` / `GITHUB_ACCESS_TOKEN` are not already set

The script will:

- Sanitize the domain name to create a repository name
- Create a private Forgejo repository `leo/<repo>` (git.leopaska.xyz); this is `origin`
- Create a private GitHub copy `l3ocifer/<repo>` with GitHub Actions off, add it as the `github` remote, and have Forgejo push-mirror every commit to it (`--no-github` skips this)
- Clone this template from Forgejo (`leo/aws-s3-cdn-acm-website`) as the `upstream-template` remote
- Set up AWS infrastructure using Terraform
- Initialize and customize a Next.js app
- Deploy the website to AWS

## Environment Variables

The following Terraform variables are used:

- `domain_name`: The domain name for your website
- `repo_name`: The name of the repository (the same on Forgejo and on the GitHub mirror)
- `tf_state_bucket_name`: The name of the S3 bucket for Terraform state
- `website_bucket_name`: The name of the S3 bucket for the website

These variables are managed through Terraform and do not need to be set as environment variables.

## Notes

- Where the code lives: Forgejo is the source of truth. GitHub is an offsite backup that only Forgejo's push mirror writes to: never push to it, open PRs or file issues there (the next mirror sync overwrites them). There is no fallback to a GitHub-primary repo: without a Forgejo token the script stops.
- SSH Authentication: Git uses SSH. Forgejo fetches over `git@git.leopaska.xyz` and pushes over `ssh://git@git-ssh.leopaska.xyz` (the Cloudflare TCP tunnel).
- AWS Configuration: Make sure your AWS CLI is configured (`aws configure`) and you have the necessary permissions.
- Environment Variables: Sensitive information like `GITHUB_ACCESS_TOKEN` should be handled securely and not committed to version control.
- Virtual Environment: The script creates a temporary virtual environment for its execution and cleans it up afterwards, regardless of success or failure.

## Troubleshooting

- Token Errors: `FORGEJO_TOKEN` and `GITHUB_ACCESS_TOKEN` load from Vaultwarden (`eval "$(vw-env core)"`). The push mirror uses `FORGEJO_GH_MIRROR_PAT`, else `GITHUB_ACCESS_TOKEN`.
- AWS Permission Errors: Verify that your AWS credentials have the necessary permissions for the services used.
- Dependency Issues: Make sure all required tools are installed (Python, Git, AWS CLI, Terraform, Node.js).

## License

This project is licensed under the Leo Paska License.

## Teardown Process

To completely remove the website and all associated resources, use the `teardown_website.py` script - it mostly works...

## Updating the Website

After making changes to your Next.js app, you can update the deployed website using the `update_site.sh` script:

1. Make sure you're in the root directory of your website project.

2. Run the update script:

   ```bash
   ./update_site.sh
   ```

This script will:
- Build the Next.js app
- Sync the built files to the S3 bucket
- Invalidate the CloudFront distribution cache

Make sure you have the necessary AWS credentials configured before running the update script.
