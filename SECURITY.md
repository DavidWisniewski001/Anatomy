# Security

## What is in scope

Anatomy is a set of instructions, a drawing kit and local Node scripts. The scripts that start Chrome (`capture.mjs`, `drive.mjs`, `lines.mjs`, `turn-check.mjs`, `print.mjs`) run it headless with a throwaway profile and `--allow-file-access-from-files`, and `drive.mjs` runs JavaScript you pass it in the page. On Linux they also start Chrome with `--no-sandbox`, which removes a layer of browser protection. Point them only at pages you trust.

A security problem is anything in this repository that could let a page, a prompt or a file run code, read files or reach the network in a way the user did not ask for: in the kit, in the scripts, in the built example pages, or in instructions in `SKILL.md` and `references/` that would lead Claude to do something unsafe.

## Supported versions

Only the latest commit on `main` is supported.

## Reporting a vulnerability

Please don't put the details of a security problem in a public issue. If private vulnerability reporting is turned on for this repository, use it (Security tab, "Report a vulnerability"). Otherwise open an issue that only asks for a private contact.

Include what you found, how to reproduce it, and what it could let someone do.
