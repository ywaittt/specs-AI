# Starter Task List

## Immediate
- [ ] create repo structure - NOT checked
- [ ] add canonical schemas from this starter pack - check
- [ ] build fixture folder with 3 to 5 real sample VIN decode payloads
- [ ] implement the vehicle normalizer
- [ ] write unit tests for normalization 

## Retrieval foundation
- [ ] define first 2 to 4 retrieval sources
- [ ] implement official-source retriever interface
- [ ] implement general-source retriever interface
- [ ] normalize raw hits into evidence items
- [ ] add dedupe by URL + issue label + component

## Scoring
- [ ] implement match-level classifier
- [ ] implement source-quality scoring
- [ ] implement simple confidence formula
- [ ] group evidence into findings
- [ ] add contradiction handling

## Summarization
- [ ] write system prompt for summarizer
- [ ] enforce output schema validation
- [ ] add examples for likely / possible / insufficient evidence cases

## Quality
- [ ] build golden test cases
- [ ] test no-evidence scenarios
- [ ] test noisy forum-heavy scenarios
- [ ] verify the system can return "not supported"

## Nice next steps after MVP
- [ ] caching
- [ ] source-specific adapters
- [ ] country-aware recall coverage
- [ ] simple web UI
