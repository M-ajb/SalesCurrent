# Anonymous access foundation

This document records the result of course section 2, **Enabling App for Anonymous User**. It corresponds to user story `SAL-45 / SC-004`.

## Purpose

Allow unauthenticated visitors to reach dedicated Login and Registration pages while limiting them to the `Anonymous` application role. This milestone provides the interface and data foundation; real authentication and account creation are implemented in a later story.

## Implementation

### Security and navigation

- Application security level is `Production`.
- Anonymous users are enabled and assigned the `Anonymous` role.
- The role includes `Anonymous.Anonymous`, `Atlas_Core.User` and `System.User`.
- `Anonymous.Login_Web` is the anonymous role-based home page and sign-in page.
- Strict page URL checking and security checks are enabled.

### Form model

`Anonymous.Anonymous` is a non-persistent entity used as a temporary form model. It contains:

- `Mail`
- `Name`
- `SurName`
- `BirthDate`
- `Gender`
- `Username`
- `Password`

`Gender` uses the `ENUM_Gender` enumeration with `Male`, `Female` and `Other`.

### Data source

Both pages use `Anonymous.DS_Login` as their Data View source:

`Start` → `Create Anonymous` → `Return $NewAnonymous`

The object is not committed to the database. It only gives the page an editable context for the form fields.

### Pages

`Login_Web` contains Username and Password fields. Its Register navigation button opens `Register_Web`.

`Register_Web` contains Mail, Name, SurName, BirthDate, Gender, Username and Password fields. Gender is implemented with a Combo box bound to the enumeration. Its Login navigation button opens `Login_Web`.

The Layout Grid centers the content. Width, padding and box shadow are applied to the Data View so that the form appears as a compact card instead of a full-height shadowed container.

## Verification

Verified locally on 9 September 2026:

- Mendix runtime starts successfully;
- Studio Pro reports `0 Errors` and `0 Deprecations`;
- both pages load for an anonymous visitor;
- Login → Register navigation works;
- Register → Login navigation works;
- all registration fields are visible;
- the Gender Combo box exposes the three expected options;
- both Data Views call `DS_Login`;
- card alignment and shadow render correctly.

Studio Pro reports warnings for the primary Login and Register buttons because they do not yet have actions. This is expected at this milestone: their business logic belongs to the later secure authentication and registration story.

## Next milestone

Implement secure login and account registration, add validation and connect the primary buttons to their respective flows (`SAL-46 / SC-005`).
