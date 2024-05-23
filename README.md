<!-- SPDX-License-Identifier: Apache-2.0 -->

# tms-configuration
Transaction Monitoring Service configurations for full-service deployment

From 20231005 onwards, when loading a configuration, the configuration for rule 078 has to be loaded separately depending on whether pain.001/013 is enabled or disabled on the target environment. In general the default expectation is for pain.001/013 to be enabled.

For the latest version of the config, from 20231023 onwards, the unique constraints applied to the configuration collections in ArangoDB means that the custom configuration for rule 078 has to be applied before the full rule configuration collection is executed so that the configuration "place" for rule 078 is taken up and the "default" rule 078 for pain.001/013 enabled is not uploaded. If pain.001/013 is enabled do not execute the POST Rule 078 request.
