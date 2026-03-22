# Hat Registry Sandbox

This repository is a level-2 sandbox for validating the GitHub-first Hat Registry flow with real collection packages.

It contains:
- one starter collection
- one advanced multi-backend collection
- one forked collection
- a registry index file that points at the repo structure

Purpose:
- test package layout in a real repo
- test provenance and lineage fields against concrete files
- test what install/publish/fork flows feel like when the source is an actual repository

Suggested next GitHub-side step:
- publish this repo under a real GitHub URL
- create tags/releases matching the versions referenced in `hat-registry-index/collections.v1.json`
