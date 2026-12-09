# AWS Deployment

## Hosting Strategy

This site is a static Next.js export (`output: 'export'`) hosted on AWS with S3 + CloudFront. There is no server runtime, so SSR, ISR and middleware are not available.

- Private S3 bucket `mfpmartins-dev-website`, served through CloudFront with Origin Access Control
- Infrastructure is managed with Terraform in `infra/` (applied by the pipeline) and `infra/bootstrap/` (applied manually: state bucket, lock table, GitHub OIDC deploy role)
- See `DEPLOYMENT.md` for the full architecture, pipeline and rollback steps

## Infrastructure Considerations

- Custom domain mfpmartins.dev with external DNS (Porkbun)
- HTTPS via ACM (certificate in us-east-1, used by CloudFront)
- Security headers come from a CloudFront response headers policy; URL rewrites and the www redirect from a CloudFront function
- No secrets in code. The pipeline authenticates to AWS with GitHub OIDC (no stored access keys)

## Build & Deploy

- Build command: `npm run build` (outputs `out/`)
- CI/CD is GitHub Actions (`.github/workflows/deploy.yml`): validate, scan, Terraform plan, apply (manual approval in the `production` environment), `aws s3 sync` and CloudFront invalidation
- Changes reach `main` only through pull requests that pass the `Validate` and `Preflight SAST` checks

## Performance

- Target Lighthouse scores of 90+ across all categories
- Images are served unoptimized (static export); keep source images small
- Leverage static generation where possible
- Minimize client-side JavaScript bundle size
