# Unit 4 Lesson 2 - Handing over to the development team

## Goal 🎯

The goal of this unit is to enhance the output of our Terraform configuration for a handover of the setup to a development team.

## Making the handover to development smooth 🛠️

### Motivation

The main purpose of setting up the infrastructure is the enablement of a development team so that the team gets a good starting point and can focus on developing a business application. Probably the development team requested some infrastructure for they project and now we have finished the setup and want to inform them that the setup is ready.

We want to make this as comfortable for the development team as possible, so we want to provide the *URL to the SAP BTP subaccount*, the *URL to the Cloud Foundry space* and the *API endpoint of the Cloud Foundry environment*. This why they do not have to find the right places in a SAP BTP global account, but have everything that they need at hand.

As we already know, we can use output values to surface this information in Terraform and then use this output to transfer it into a ticket, an email or a Microsoft Teams or Slack message.

### Adding the URL to the subaccount

Let us add the information. We already have the API endpoint as part of the output values of the BTP setup. So we need to add the URL of the subaccount. As there is no field that contains this information we must construct it by ourselves. The structure of this URL for our setup on an SAP BTP trial account is:

```terraform
https://account.hanatrial.ondemand.com/trial/#/globalaccount/<Global Account ID>/subaccount/<Subaccount ID>
```

We already have the ID of the subaccount. but we do not yet have the ID of the global account. Luckily there is a data source that we can use to get this information namely the [`btp_globalaccount`](https://registry.terraform.io/providers/SAP/btp/latest/docs/data-sources/globalaccount). We know what we have to do right?

Let us first add this data source to the `main.tf` file in the directory `learning-terraform-on-sapbtp/BTP`. We put it right at the beginning of the file in front of the `locals` block:

```terraform
data "btp_globalaccount" "this" {}
```

Next we add a new output value to the `outputs.tf` in the directory `learning-terraform-on-sapbtp/BTP`:

```terraform
output "subaccount_url" {
  value       = "https://account.hanatrial.ondemand.com/trial/#/globalaccount/${data.btp_globalaccount.this.id}/subaccount/${btp_subaccount.project_subaccount.id}"
  description = "The SAP BTP subaccount URL"
}
```

Here we reference the two IDs, one from the data source for the global account,  the other one form the resource of the subaccount.

That's it. Let's see if it works. We switch to the terminal and make sure that we are in the directory `learning-terraform-on-sapbtp/BTP`. First of course we do our homework by executing:

```bash
terraform fmt
terraform validate
```

No issues as expected, so let us directly apply the changes as they do not result in any changes of the configuration:

```bash
terraform apply
```
We are prompted to accept the changes to the output, which we do as this is what we intended.

The output should look like this:

![console output of terraform apply with output of SAP BTP subaccount URL](./images/u4l2_terraform_apply_output_btp.png)

Excellent, we have the URL as output. Let's switch to the Cloud Foundry space

### Adding the URL to the Cloud Foundry space

The URL to the Cloud Foundry space is constructed in a similar fashion as the URL to the subaccount:

```terraform
https://account.hanatrial.ondemand.com/trial/#/globalaccount/<Global Account ID>/subaccount/<Subaccount ID>/org/<ORG ID>/space/<Space ID>/applications
```

The first part is the same as for the subaccount, we just need to add the ID of the organization as well as the ID of the space. We have that at hand namely via the variable `cf_org_id` or as information from the resource `cloudfoundry_space`.

To get the first part of the URL that we already constructed we decide to use the output value of the previous step as input for the cloud foundry setup. For that we add a variable to the `variables.tf` in the `CloudFoundry` directory:

```terraform
variable "subaccount_url" {
  description = "The SAP BTP subaccount URL"
  type        = string
}
```

We do not use that in the configuration but reference it in the definition of the output values. Next we create a new file called `outputs.tf` in the `CloudFoundry` directory and add the following content:

```terraform
output "cf_space_url" {
  value       = "${var.subaccount_url}/org/${var.cf_org_id}/space/${cloudfoundry_space.project_space.id}/applications"
  description = "The Cloud Foundry space URL"
}
```
We construct the URL by combining the variable `subaccount_url` and filling in the blanks for the ID of the organization using the variable `cf_org_id` and the ID of the space via the corresponding field of the resource `cloudfoundry_space`.

Last thing we need to to is to add the value of the subaccount URL to the `terraform.tfvars` file.

```terraform
subaccount_url     = "<URL of SAP BTP subaccount>"
```

> [!TIP]
> If we do not have it at hand, we can always use the `terraform output` command in the `BTP` directory to get the value

Done. As for the SAP BTP part, let's see if thing work. We switch to the directory `CloudFoundry` and do our homework:

```bash
terraform fmt
terraform validate
```

Looks good, the let's apply the change:

```bash
terraform apply
```

As before we are prompted to accept the changes to the output, which we do as this is what we intended.

The output should look like this:

![console output of terraform apply with output of CF space URL](./images/u4l2_terraform_apply_output_cf.png)

Success, we made the information that we would like to hand over to our developers available as output values.

## Bonus

To make things more tangible we created a sample setup of this lesson using [GitHub Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues) including the [issue form feature](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms) for the request a [GitHub Action](https://docs.github.com/en/actions) to execute the setup and a [GitHub environment](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment) to model the approval.

### Demo security limitations

> [!WARNING]
> This workflow is a teaching example for an isolated trial account. It must not be used unchanged in production or with credentials that also grant access to production accounts.

The sample deliberately reuses `BTP_USERNAME` and `BTP_PASSWORD` for both BTP provisioning and Cloud Foundry authentication (`CF_USER` and `CF_PASSWORD`). This simplifies course setup but is a security shortcut. When the configured user is a global-account administrator, the workflow can exercise those broad privileges on every run, including privileges unnecessary for the Cloud Foundry step. Compromise of the credentials exposes all permissions granted to that identity.

**Trust the Cloud Foundry endpoint:** The workflow passes the BTP output `cf_api_url` to the Cloud Foundry provider without restricting its scheme or hostname. Follow the [endpoint verification guidance in Unit 4 Lesson 1](../lesson_1/README.md#cloud-foundry-provider-configuration) before running the sample. Protect the configuration, runner environment, and BTP output handover from modification by untrusted parties. A malicious endpoint can direct authentication to an attacker even over HTTPS. For production, enforce HTTPS and an explicitly approved set of API endpoints before configuring the provider, and keep TLS certificate validation enabled. These checks are not implemented by this sample; this documentation does not prevent credential disclosure.

The sample does not implement separate automation identities, least-privilege role assignments, or credential rotation. Platform audit records identify the shared authenticated user, so they alone cannot distinguish a workflow run from that user's manual actions. GitHub issue, approval, and run records provide additional context, but require correlation with platform logs.

Before adapting this example for production:

- Use separate, dedicated automation identities for BTP and Cloud Foundry, with distinct credentials; do not reuse a person's login. Separate secret names pointing to the same identity do not provide privilege separation.
- For production, we recommend stronger authentication setups such as X.509 certificate authentication or short-lived JWT-based authentication, where supported by the selected providers and identity setup. Verify support separately for BTP and Cloud Foundry. Protect certificate private keys, manage certificate renewal and revocation, and restrict JWT issuer, audience, lifetime, and permissions as supported by the authentication flow. These mechanisms do not replace least-privilege role assignments or audit controls.
- Grant only the roles needed for the actual operations and scope them to the relevant directory, subaccount, organization, or space where supported. Keep any required global-account administration in a separately controlled provisioning stage; ordinary Cloud Foundry operations must not carry those privileges.
- Isolate privileged provisioning and Cloud Foundry work in separate jobs with separate runners and protected environments. Make only the credentials needed for each stage available to it; splitting identities within the same job is insufficient to contain a compromised runner.
- Configure required reviewers and deployment restrictions on the GitHub environments, and store credentials as environment secrets. The `environment: dev` entry alone does not enforce approval. Review workflow changes and validate issue input before passing it to shell commands or Terraform.
- Define credential ownership, expiry, rotation, and revocation procedures. Prefer short-lived credentials where supported by the chosen provider and identity setup; otherwise rotate stored passwords through your secret management process. Revoke demo credentials after the exercise.
- Retain and correlate platform audit logs with the GitHub requester, approver, workflow run, and deployed revision so actions can be traced to a specific automation execution.

These are requirements for adapting the demo, not controls implemented by this sample. Documenting the shortcut does not reduce the permissions of the configured identity.

**Issue and workflow visibility:** This demo collects a space manager's email in an issue and posts account and space URLs back to that issue. Workflow logs can also contain submitted values and infrastructure identifiers. For a runnable exercise, use a private repository restricted to the intended participants and an isolated trial account. For public demonstrations, use synthetic requests and example outputs; synthetic emails will not provision real user roles. Approval gates do not hide submitted issue content.

Before adapting this pattern for production, collect personal information through an access-controlled channel, restrict access to provisioning results and logs, and avoid logging personal information unnecessarily. URLs and account IDs are not credentials, but can reveal organizational context. This guidance does not enforce access restrictions or prevent disclosure on its own.

### State and cleanup limitations

This workflow demonstrates provisioning and handover only. With the supplied Terraform configurations, both the BTP and Cloud Foundry state files are stored locally on the temporary runner and are lost after the job; the created cloud resources remain. Rerunning a request can create additional resources because a fresh state generates a new subaccount UUID. The workflow provides no subsequent drift checks or Terraform destroy path for previously created resources.

Use an isolated trial account, record the created resources, and clean them up manually after the exercise, including resources left by failed or cancelled runs. Inspect the trial account after a failure even if no success comment was posted to the issue. Remove Cloud Foundry space resources before the BTP resources that contain them. Alternatively, supported resources can be imported into a new Terraform state to restore management. The later lessons' local `terraform destroy` instructions require the corresponding state; a fresh checkout cannot destroy resources created by this workflow.

The sample uses `cancel-in-progress: false` so a newer request does not automatically cancel an active provisioning run. Manual cancellation, timeouts, and failures can still leave partial infrastructure. The shared concurrency group is not a durable request queue: newer requests can replace pending runs, so run this demo one request at a time and check each run's status.

When required reviewers are configured, environment approval approves the request before execution, not a generated Terraform plan. Each `apply -auto-approve` calculates and executes its plan without a separate plan review. Terraform does not automatically roll back changes after an error, even with persistent state.

Before extending this demo for ongoing infrastructure management:

- Configure a persistent, access-controlled, encrypted remote backend with state locking. Use separate stable state keys or workspaces for each project's BTP and Cloud Foundry configurations, and reuse them on retries and updates. Do not use a new workflow run ID as the state identifier. State and saved plans can contain sensitive data; do not commit them to Git.
- Generate and review a saved plan before applying that exact plan for each configuration. The Cloud Foundry stage needs the outputs of the BTP stage.
- Use the retained state for drift checks and a documented destroy process, removing Cloud Foundry resources before BTP resources. Inspect and reconcile partial deployments before retrying; neither state locking nor workflow concurrency provides automatic rollback.

These extensions are not implemented by this teaching sample. This documentation explains the limitations; it does not preserve state or clean up resources automatically.

### Demo flow and samples

The flow is:

1. A team requests a new subaccount via an issue. The requester has to enter some basic information into the form.
1. Once the issue is created a GitHub Action workflow picks up the issue. The workflow is attached to a GitHub deployment environment. Configure required reviewers on that environment so the admin team must approve before provisioning starts.
1. After the approval the workflow extracts the information from the issue and starts the provisioning. First the subaccount and the Cloud Foundry Environment get created. The output is used in the second step to create the Cloud Foundry space.
1. Once the deployment finished successfully the issue gets updated with the output relevant for the development team i.e., the URL of the subaccount and the Cloud Foundry space, as well as the API endpoint of the Cloud Foundry environment.

You find the code in this lesson's `samples` directory:

- The issue template [`account_request.yml`](samples/account_request.yml)
- The GitHub Action workflow [`project-provisioning.yml`](samples/project-provisioning.yml)

You can also find the corresponding setup in this [GitHub repository](https://github.com/btp-automation-scenarios/terraform-multistep-approval).

## Summary 🪄

To make the onboarding of development teams a smooth experience we added some additional output values to our configuration. We also leveraged one additional data source to fetch the information from our global account.

With that let us continue with [Unit 4 Lesson 3 - Extracting reuseable logic into modules](../lesson_3/README.md)

## Sample Solution 🛟

You find the sample solution in the directory `units/unit_4/lesson_2/solution_u4_l2`.
