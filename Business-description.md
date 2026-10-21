<!-- ekos-docs:managed -->
# Business description

## Purpose

_Why this data product exists: the decisions it supports and for whom._

## Scope

_What is in scope._

**Out of scope:** _What is deliberately not covered._

## Source system

Pagila, the DVD-rental sample database for PostgreSQL, loaded into the sandbox's lh-postgres by deploy/fixtures/pagila.sh (pinned to commit 9baf49c, checked by SHA-256). Used here as the demo source; it is not a production system.

The pipeline reads **16 tables** from PostgreSQL 18 (Pagila) (Trino catalog `pagila`).

## Owners and stakeholders

_Data owner, data steward, technical owner, approvers of gold marts (stakeholder + data engineer, RFC 0195)._

## Consumers

_Reports, dashboards, applications and teams that read the gold marts._

## Business questions answered (gold marts)

_No gold mart descriptions yet. A stakeholder writes one in `marts/<name>.md`; `lakehouse gold draft` turns it into a proposal._
