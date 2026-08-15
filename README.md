# jenkins-shared-library

Reusable Jenkins pipeline steps (Groovy) intended to unify the VM and container deployment paths used across the [Expense project](https://github.com/akhildanda/expense-infra-dev).

## Role in the Expense project

```
vars/
 ├─ nodejsVM.groovy         # build+deploy steps for the EC2/ASG (Nexus) path
 ├─ nodejsEKS.groovy        # build+deploy steps for the Docker/EKS (Helm) path
 ├─ pipelineDecission.groovy# picks VM vs EKS per app/repo
 ├─ pipelineGlobals.groovy  # shared constants (Nexus URL, AWS account/region, etc.)
 └─ nonProdPipeline.groovy  # non-prod pipeline wrapper
```

This library is the intended single source of truth for "should this app deploy to EC2 or EKS," replacing the current state where [backend](https://github.com/akhildanda/backend) and [frontend](https://github.com/akhildanda/frontend) each hardcode their own path directly in their `Jenkinsfile`. Wiring their pipelines to `@Library` this repo is on the roadmap — see [expense-infra-dev](https://github.com/akhildanda/expense-infra-dev#known-limitations--roadmap).

## Related repos

Runs on the Jenkins server provisioned by [terraform-aws-tools](https://github.com/akhildanda/terraform-aws-tools).

Full architecture and repo map: [expense-infra-dev](https://github.com/akhildanda/expense-infra-dev#repositories-in-this-project).
