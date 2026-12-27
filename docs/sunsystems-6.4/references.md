# SunSystems reference notes

This is a small, intentionally limited starter source set. It does **not** provide a complete SunSystems 6.4 knowledge base or an error-code catalog.

## Third-party SunSystems 6 datamodel

- **Source:** [OpenDatamodels/SunSystems6 README](https://github.com/OpenDatamodels/SunSystems6)
- **Source type:** Public third-party GitHub project; not Infor documentation.
- **What the source says:** It describes an open-source polymorphic datamodel for Infor SunSystems version 6 for use with Sharperlight. Its README says queries use the SQL Server database for core modules and writeback uses SunSystems Connect (SSC).
- **Applicability limit:** The README says “version 6,” but does not establish compatibility with on-premises 6.4, describe a specific 6.4 service pack, or document accounting workflows, supported repair steps, or error-code meanings.
- **Allowed use:** Mention it only as a lead when a user specifically asks about this public Sharperlight datamodel or SSC writeback. Tell the user to verify applicability with their administrator/vendor before relying on it. Do not use it to infer the customer's database schema or recommend SQL, writeback, configuration changes, or production actions.

## Missing authoritative material

No official Infor SunSystems on-premises 6.4 manual, release note, or error catalog was available during preparation. Obtain the licensed 6.4 documentation and the installation's matching service-pack/hotfix references through the organization's entitled Infor documentation or support access, then add authorized copies under this directory. Until those sources are available, the agent must state when a 6.4 behavior or error code cannot be verified.
