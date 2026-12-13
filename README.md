# Real Estate Management | Odoo 18

An Odoo server-framework learning project that models real estate listings and buyer offers. The custom addon demonstrates how Python business logic, the Odoo ORM, XML views, and PostgreSQL work together in an ERP application.

## Features

- Property records, types, tags, and physical attributes
- Buyer offers, deadlines, and acceptance or refusal actions
- Property status tracking from new listings to sale or cancellation
- Computed total area, best offer price, and offer counts
- Relational fields connecting properties, offers, buyers, and salespeople
- SQL constraints, Python validation, and onchange behavior
- Native Odoo menus, form and list views, access control entries, and an extension of the user model

## Technical stack

Odoo 18, Python 3.12 (original development environment), Odoo ORM, XML, PostgreSQL.

## Source guide

| File or directory | Responsibility |
| --- | --- |
| [`__manifest__.py`](__manifest__.py) | Module metadata and dependencies |
| [`models/estate_property.py`](models/estate_property.py) | Property fields, computed values, and workflow actions |
| [`models/estate_property_offer.py`](models/estate_property_offer.py) | Offer records, validity, deadlines, and acceptance actions |
| [`models/estate_property_type.py`](models/estate_property_type.py) | Property types and offer counts |
| [`models/inherited_model.py`](models/inherited_model.py) | Extension of the native user model |
| [`views/`](views/) | Odoo interface and menus |
| [`security/ir.model.access.csv`](security/ir.model.access.csv) | Model access permissions |

## Local exploration

Use a compatible Odoo 18 development environment with PostgreSQL. Place this repository in an Odoo custom addons directory (for example, as `estate`), add the parent directory to Odoo's addons path, update the Apps list, and locate the Real Estate application.

## Scope and status

This is a tutorial-based learning project, not a production real estate application. The published module declares a dependency on `base`; accounting and invoicing integration is not included in the published addon. Installation and automated tests have not been independently reverified.

## Learning reference

[Odoo 18 — Server framework 101](https://www.odoo.com/documentation/18.0/developer/tutorials/server_framework_101.html)

## Author

Justine Josh Larona — Computer Science student interested in Odoo development and ERP implementation.

[LinkedIn](https://www.linkedin.com/in/justine-josh-larona-79428a36a/)
