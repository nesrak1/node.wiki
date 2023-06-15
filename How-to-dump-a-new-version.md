Obviously you won't have write access to this repo, so here's what you do:

1. Fork node
2. `git clone https://github.com/<username>/node`
3. `git checkout -b <version>_edits <version>` (for example, <version> could be `v19.1.2`)
4. Change your source to these changes: https://github.com/nesrak1/node/commit/56f2fc79d14ca50442870b7d181209d8cb981191
5. `git push origin`
6. Wait for build to finish
7. Download binary
8. Run `mksnapshot generate_combustion_info` or `wine mksnapshot generate_combustion_info` depending on Windows or Linux
9. Copy the pieces to the right spot in combustion reactor's source