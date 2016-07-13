## Open Social Release Tags
Open Social uses a three-part semantic versioning nomenclature within the
constraints of drupal.org's current capabilities. See
[this drupal.org issue](https://www.drupal.org/node/1612910) for the latest.

The three parts of our versioning system are MAJOR.FEATURE.SPRINT. However, due
to the current constraints of drupal.org, there is no separator between the
FEATURE and SPRINT digits. This also limits Open Social to ten sprint releases
before releasing a new feature.

Given the following tag: 8.x-1.23:

|       |                              |
|-------|------------------------------|
| __8__ | Major version of Drupal Core |
| __x__ | Works with any minor version of the indicated Major version of Drupal core |
| __1__ | Major version of Open Social |
| __2__ | Feature release of Open Social |
| __3__ | Sprint release between feature releases |

Open Social typically makes a sprint release every four weeks. We'll also use
sprint releases to package new minor releases of Drupal Core with Open Social as
they become available. Drupal Packagist does not allow patch release specificity
for Drupal core. That is, even if Open Social were to specify `drupal/core:8.0.5`,
Drupal Packagist would convert that to `drupal/core:~8.0.5` (note the tilde). As
a result, Open Social will not make releases for Drupal Core Patch Releases.

Open Social release tags are synchronised with releases of Open Social's [Composer-based installer](https://github.com/acquia/lightning-project).
Since the installer is not distributed on drupal.org, Open Social version 8.x-1.23
corresponds with installer version 8.1.2-patch3, and so on.