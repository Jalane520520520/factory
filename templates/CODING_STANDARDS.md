# Coding standards

The review rules for this repo: judgement calls only. What the project's check
command and CI already enforce (tests, lint, formatting) is left to the tools.

Apply every rule below to each hunk of the diff.

## What this project is

One paragraph: what it does, who uses it, where it runs.

## Client rules (never change them)

The client's own requirements, in their words, each with the date they said it.

## Code

1. A comment says why, not what. A name says what the thing is.
2. State lives once; derive the rest.
3. Keep secrets out of logs.

## Tests and commits

1. A test is named for the behaviour and goes through the public interface.
   Build and fix test-first.
2. A commit does one thing and says why.
