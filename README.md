# Celestial Bodies Database

A PostgreSQL relational database modeling the structure of the universe: galaxies, stars, planets, and moons, connected through a normalized schema with enforced referential integrity. Built as part of freeCodeCamp's Relational Databases certification.

## What This Demonstrates

This project covers core relational database design skills directly applicable to backend, data, and integration engineering roles:

- **Schema normalization**: galaxy types and planet types are extracted into their own lookup tables rather than stored as free-text strings, reducing redundancy and keeping classification data consistent.
- **Primary and foreign key design**: every table uses an auto-incrementing integer primary key (via `SERIAL`/sequence), and child tables reference their parent through foreign key constraints, for example `star.galaxy_id → galaxy.galaxy_id`.
- **Hierarchical data modeling**: the schema mirrors a real-world containment hierarchy (galaxy contains stars, stars contain planets, planets contain moons), a pattern common in org charts, file systems, and any parent/child business data.
- **Data integrity constraints**: `NOT NULL` constraints on required fields, `UNIQUE` constraints on names to prevent duplicate entries, and foreign keys to prevent orphaned records.
- **SQL data types in practice**: appropriate use of `boolean`, `numeric(10,2)` for precise distance values, `text` for variable-length descriptions, and `character varying` with explicit length limits.

## Schema Overview

| Table | Purpose | Key Relationships |
|---|---|---|
| `galaxy` | Top-level entity | References `galaxy_type` |
| `galaxy_type` | Lookup table (spiral, elliptical, irregular, lenticular) | Referenced by `galaxy` |
| `star` | Stars within a galaxy | References `galaxy` |
| `planet` | Planets orbiting a star | References `star`, `planet_type` |
| `planet_type` | Lookup table (terrestrial, gas giant, ice giant, dwarf) | Referenced by `planet` |
| `moon` | Moons orbiting a planet | References `planet` |

Every table also tracks shared attributes: `has_life`, `is_spherical`, `age_in_millions_of_years`, and (where relevant) `distance_from_earth`.

## A Few Easter Eggs

Alongside our actual solar system, the dataset includes a few planets pulled from favorite games and shows: Nessus (Destiny), Pandora (Borderlands), and New Arrakis (a Dune nod). Small detail, but it made working through the exercise a lot more fun, and it's a quick example of taking a course's sample dataset and personalizing it rather than just running canned inserts.

## Running This Project

This repo contains the SQL dump (`universe.sql`) of the completed database. To run the actual guided exercise environment:

1. Install [Docker Engine](https://docs.docker.com/engine/) and [VS Code](https://code.visualstudio.com/download) with the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension.
2. Clone freeCodeCamp's dev environment: `git clone https://github.com/freeCodeCamp/rdb-alpha`
3. Open the folder in VS Code and run `Dev Containers: Rebuild Container and Reopen in Container`.
4. Once built, run `CodeRoad: Start` and provide the [Celestial Bodies Database tutorial.json URL](https://raw.githubusercontent.com/freeCodeCamp/learn-celestial-bodies-database/main/tutorial.json) to follow the original guided steps.

To restore this specific database from the SQL dump in a local PostgreSQL instance:

```bash
psql -U your_username -f universe.sql
```

## Course

Part of [freeCodeCamp's Relational Database Certification](https://www.freecodecamp.org/learn/relational-database/).
