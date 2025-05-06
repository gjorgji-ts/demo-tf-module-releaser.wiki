# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_route53" {
  source = "git::https://github.com/gjorgji-ts/demo-tf-module-releaser.git?ref=aws/route53/v0.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | ~> 1.11.0 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | ~> 5.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | ~> 5.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_route53_record.record](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route53_record) | resource |
| [aws_route53_zone.zone](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route53_zone) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_cost_center"></a> [cost\_center](#input\_cost\_center) | Cost center for tagging the route53 resources | `string` | n/a | yes |
| <a name="input_environment"></a> [environment](#input\_environment) | Environment for the route53 resources (e.g., dev, staging, prod) | `string` | n/a | yes |
| <a name="input_records"></a> [records](#input\_records) | List of DNS records to create in the hosted zone. Provide one or more. | <pre>list(object({<br/>    name   = string<br/>    type   = string<br/>    ttl    = number<br/>    values = list(string)<br/>  }))</pre> | n/a | yes |
| <a name="input_zone_name"></a> [zone\_name](#input\_zone\_name) | The name of the Route53 hosted zone (e.g., example.com) | `string` | n/a | yes |
| <a name="input_additional_tags"></a> [additional\_tags](#input\_additional\_tags) | Additional tags for the route53 resources | `map(string)` | `{}` | no |
| <a name="input_comment"></a> [comment](#input\_comment) | A comment for the hosted zone (optional) | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_record_fqdns"></a> [record\_fqdns](#output\_record\_fqdns) | Map of FQDNs for all Route53 records |
| <a name="output_record_types"></a> [record\_types](#output\_record\_types) | Map of types for all Route53 records |
| <a name="output_zone_id"></a> [zone\_id](#output\_zone\_id) | The ID of the Route53 hosted zone |
| <a name="output_zone_name"></a> [zone\_name](#output\_zone\_name) | The name of the Route53 hosted zone |

<!-- END_TF_DOCS -->

# Changelog

## `v0.1.0` (2025-05-06)

- :twisted_rightwards_arrows:**[PR #1](https://github.com/gjorgji-ts/demo-tf-module-releaser/pull/1)** - feat: release aws modules