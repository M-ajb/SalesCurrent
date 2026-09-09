# SalesCurrent

SalesCurrent is a Mendix sales-management application for products, inventory, warehouses, user accounts and sales transactions. The project is being developed incrementally with documented user stories, security checks and tested milestones.

## Current milestone

The public-access foundation is complete:

- anonymous users can open the application safely;
- dedicated Login and Registration pages are available;
- both pages use a non-persistent form model supplied by a microflow;
- users can navigate between Login and Registration;
- registration captures email, name, surname, birth date, gender, username and password;
- the responsive pages share consistent, centered card styling.

The actual authentication and account-creation actions are intentionally scheduled for the next authentication milestone.

## Technical overview

- Mendix Studio Pro 11.12.2
- Production-level application security
- Role-based anonymous access
- Responsive web profile
- Git-based version control

## Documentation

- [Anonymous access foundation](docs/section-02-anonymous-access.md)

## Project status

Development is active. Each completed milestone is validated locally before being committed and pushed.

