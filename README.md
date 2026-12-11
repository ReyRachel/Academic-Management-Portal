# Academic-Management-Portal

An academic management portal for students, faculty and administrators, with groups, assignments, submissions and attendance workflows.

Based on [SouravGRoy/Sourav-PCL-Portal](https://github.com/SouravGRoy/Sourav-PCL-Portal). The original documentation is preserved in [README.original.md](README.original.md).

## Technology

Next.js, React, TypeScript, Tailwind CSS and Supabase.

## Getting started

Prerequisites include Node.js and npm. Some integrations require separate service accounts and credentials.

Run npm install, configure the Supabase environment variables used by the application, then run npm run dev and open http://localhost:3000. Consult the original guide and deployment documentation for database setup.

## Project guide

Application routes live in src/app. SQL and Supabase directories contain schema and migration material, alongside additional SQL scripts in the repository root. Review the existing schema, policies and administrator setup carefully before applying scripts to a database.

## Development and deployment

Review the scripts in package.json for the available development, build and maintenance commands. Configure environment variables on the deployment platform and keep secrets out of version control. Client-exposed environment variables should contain only values intended for browsers or mobile apps.

The repository is a copy of an existing project. Features and external integrations have not been independently validated in this copy. Test authentication, permissions, integrations and database changes in a separate development environment before production use.

## Attribution and license

Source: [SouravGRoy/Sourav-PCL-Portal](https://github.com/SouravGRoy/Sourav-PCL-Portal). No license file was identified in the source repository. Check the original project's permissions before reuse or redistribution.
