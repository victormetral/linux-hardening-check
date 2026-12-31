# linux-hardening-check

[Lire en français](README.fr.md)

A command-line tool that audits the security of a Linux server, based on the ANSSI-BP-028 guide.

> Status: work in progress. No check is available yet.

## Goals

- Read the server configuration, without changing anything
- Rate each rule: green (compliant), orange (to watch), red (to fix)
- Suggest fixes, never apply them

## Reference

- [ANSSI-BP-028 guide (French)](https://messervices.cyber.gouv.fr/documents-guides/fr_np_linux_configuration-v2.0.pdf)
