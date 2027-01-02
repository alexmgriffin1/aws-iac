# gabetocci/aws-iac

CloudFormation templates for the gabetocci AWS account (012679571339), one template per stack. The Information Systems Group accounts are in a separate repository, `InformationSystemsGroup/aws-iac` (dev 975049909027, prod 211125696447), which uses the same change set workflow with an `environment` input.

## Adding or changing a stack

1. Edit the template on a pull request branch.
2. Run the `Create CloudFormation change set` GitHub Action (`cfn-change-set.yml`) with the stack name, template path and parameters.
3. The run prints a direct change set link. Gabe reviews the change set in the AWS console and executes it.
4. After execution, merge the pull request and delete the old branch.

The target account comes from the repository Actions variable `AWS_ACCOUNT_ID`. The workflow assumes the `cfn-changeset-agent` role created by `cfn-changeset-role.yml`, which can create change sets but is explicitly denied `ExecuteChangeSet`, `UpdateStack` and every other stack changing action.

`scripts/export-cf-templates.sh` and `scripts/fix-cf-formatting.py` export existing stacks from an AWS account into this repository.