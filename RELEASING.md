# Release checklist

1. Review new sources for relevance and evidence quality. Explain what each source supports and distinguish it from editorial recommendations.
2. Keep the primary README in English and link to README.fa.md at the top. Match coverage in both: purpose, use cases, instructions, example, sources and limitations.
3. Publish only reviewed material. Use synthetic examples; exclude private conversations, credentials, personal information, internal paths and data from private projects. Check the exact staged diff.
4. Pick a Semantic Versioning increment: MAJOR for incompatible changes to the documented workflow contract, MINOR for compatible additions, PATCH for compatible corrections or documentation fixes. Update the skill metadata and changelog.
5. Check the skill structure, local links and package contents. Report behavioral evaluation as unrun unless it was actually run.
6. Tag the reviewed commit with an annotated vMAJOR.MINOR.PATCH tag. Do not move or overwrite published tags. Publish a GitHub Release from that tag with the skill ZIP and SHA256SUMS.
7. Verify the remote tag, release, ZIP and checksum. Record what was actually verified.
