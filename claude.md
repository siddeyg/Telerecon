# Telerecon - Claude Code Project Guide

This file provides essential information for Claude Code (and other AI assistants) when working with the Telerecon codebase.

## Project Overview

**Telerecon** is an OSINT (Open Source Intelligence) reconnaissance framework for Telegram, written in Python. It enables security researchers and investigators to gather intelligence on Telegram users, channels, and network relationships.

**Version**: 2.1
**Language**: Python 3.7+
**License**: MIT
**Repository**: https://github.com/sockysec/Telerecon

## Quick Start for AI Assistants

### Project Purpose
Telerecon is a legitimate security research tool designed for:
- OSINT investigations
- Threat assessments
- Network analysis
- Content analysis
- Geospatial intelligence

**Important**: This is a defensive security tool. Assist with authorized security testing, research, and educational contexts only.

### Core Technologies
- **Telethon**: Async Telegram API client
- **pandas**: Data manipulation and CSV handling
- **spaCy**: Natural Language Processing
- **matplotlib/NetworkX**: Visualization
- **ReportLab**: PDF generation
- **Folium**: Interactive mapping

### Project Structure

```
Telerecon/
├── launcher.py              # Main entry point (menu system)
├── setup.py                 # Configuration wizard
├── details.py               # Credentials (generated, gitignored)
│
├── User Intelligence:
│   ├── userdetails.py       # Profile information
│   ├── recon.py             # Activity reconnaissance
│   ├── userscraper.py       # Single-channel scraping
│   └── usermultiscraper.py  # Multi-channel scraping
│
├── Channel Intelligence:
│   ├── channelscraper.py    # Channel message scraping
│   ├── channels.py          # Forward mapping (single)
│   ├── channellist.py       # Forward mapping (batch)
│   ├── urlscraper.py        # URL extraction
│   └── census.py            # Subscriber counting
│
├── Analysis & Reporting:
│   ├── network.py           # Network visualization
│   ├── selector.py          # PII/selector extraction
│   ├── metadata.py          # EXIF/GPS extraction
│   ├── frequency.py         # Temporal analysis
│   ├── ner.py               # Named Entity Recognition
│   ├── indicators.py        # Ideological indicators
│   └── assessment.py        # Threat assessment
│
└── Documentation:
    ├── README.md            # User documentation
    ├── claude.md            # This file
    ├── BUGS_AND_PATCHES.md  # Bug reports and patches
    ├── docs/
    │   ├── ARCHITECTURE.md  # Architecture documentation
    │   └── API_REFERENCE.md # Module API reference
    └── patches/             # Bug fix patches
```

## Known Issues and Bugs

### Critical Bugs (Fixed in patches/)

1. **usermultiscraper.py:100-112** - Indentation bug causing network data loss
   - **Impact**: Network analysis produces empty results
   - **Patch**: patches/patch_usermultiscraper.patch
   - **Status**: Patch available

2. **userdetails.py** - Missing asyncio import
   - **Impact**: Script crashes on execution
   - **Patch**: patches/patch_userdetails.patch
   - **Status**: Patch available

3. **assessment.py:97** - Missing comma in list
   - **Impact**: "going to" phrase never matches
   - **Patch**: patches/patch_assessment.patch
   - **Status**: Patch available

### Security Issues

4. **Multiple files** - Unsafe use of exec()
   - **Files**: launcher.py, setup.py, and 9 other scripts
   - **Issue**: `exec(open("launcher.py").read())` for navigation
   - **Risk**: Code injection vulnerability
   - **Recommendation**: Use subprocess instead

5. **setup.py** - Bare except clauses
   - **Lines**: 35, 46, 58
   - **Issue**: Catches all exceptions including KeyboardInterrupt
   - **Impact**: Cannot Ctrl+C to exit setup

See `BUGS_AND_PATCHES.md` for complete details and all patches.

## Code Patterns and Conventions

### Async/Await Pattern
All Telegram API operations use async:

```python
async with TelegramClient(phone, api_id, api_hash) as client:
    entity = await client.get_entity(channel)
    async for message in client.iter_messages(entity):
        # Process message
        await asyncio.sleep(REQUEST_DELAY)
```

### Rate Limiting
**Standard**: 1-second delay between API requests
```python
REQUEST_DELAY = 1  # seconds
await asyncio.sleep(REQUEST_DELAY)
```

### Output Structure
All user-specific data goes to: `Collection/{username}/`
All channel-specific data goes to: `Collection/{channel}/`

### Credential Management
Credentials imported from details.py:
```python
import details as ds
api_id = ds.apiID
api_hash = ds.apiHash
phone = ds.number
```

### Return to Launcher Pattern
Most scripts end with:
```python
launcher = input('Do you want to return to the launcher? (y/n)')
if launcher.lower() == 'y':
    exec(open("launcher.py").read())  # Security issue - see bugs
```

## Common Tasks for AI Assistants

### Adding a New Intelligence Module

1. Create new .py file in root directory
2. Import required dependencies and details.py
3. Implement async main() function
4. Use TelegramClient with REQUEST_DELAY
5. Save output to Collection/ directory
6. Add return-to-launcher option
7. Update launcher.py options dictionary

**Template**:
```python
import asyncio
import details as ds
from telethon import TelegramClient
import pandas as pd

REQUEST_DELAY = 1

async def collect_data(target):
    async with TelegramClient(ds.number, ds.apiID, ds.apiHash) as client:
        # Implementation
        await asyncio.sleep(REQUEST_DELAY)
        return data

async def main():
    target = input("Enter target: ")
    data = await collect_data(target)
    # Save to CSV

    launcher = input('Return to launcher? (y/n)')
    if launcher.lower() == 'y':
        exec(open("launcher.py").read())

if __name__ == '__main__':
    asyncio.run(main())
```

### Debugging Common Issues

**Issue**: Script crashes with "NameError: name 'asyncio' is not defined"
- **Solution**: Add `import asyncio` to imports

**Issue**: Network CSV is empty despite messages being collected
- **Solution**: Check indentation in network_data.append() block (see usermultiscraper bug)

**Issue**: "FloodWaitError" from Telegram
- **Solution**: Increase REQUEST_DELAY value or wait as specified

**Issue**: Script cannot find details.py
- **Solution**: Run setup.py first to generate credentials

**Issue**: spaCy model not found
- **Solution**: Run `python3 -m spacy download en_core_web_sm`

### Analyzing the Codebase

**Entry Points**:
- User starts with: `python3 launcher.py`
- First-time setup: `python3 setup.py`
- Individual scripts can run standalone

**Data Flow**:
1. launcher.py → script selection
2. Script execution via exec()
3. Telegram API interaction (async)
4. Data processing (pandas, spaCy, etc.)
5. Output generation (CSV, PDF, PNG, HTML)
6. Return to launcher (optional)

**Key Dependencies**:
- Telethon for all API operations
- pandas for CSV handling
- reportlab for PDF reports
- matplotlib/NetworkX for visualizations

## File Naming Conventions

### Input Files
- Channel lists: Any .txt or .csv file with one channel per line
- Format: `https://t.me/channelname` or `@channelname`

### Output Files

**User Intelligence**:
- `{username}_userdetails.txt` - Profile info
- `{username}_profile.jpg` - Profile picture
- `{username}_messages.csv` - All messages
- `{username}_network.csv` - Network interactions
- `{username}_Activity.csv` - Activity report

**Analysis Reports**:
- `{username}_keyphrase_report.pdf` - Selector extraction
- `{username}_ideologicalindicators_report.pdf` - Ideological analysis
- `{username}_threat_assessment.pdf` - Threat assessment
- `{username}_network_visualization.png` - Network graph
- `{username}_gps_metadata.csv` - GPS data
- `{username}_GPSmetadata_map.html` - Interactive map
- `visualization_report_{username}.pdf` - Temporal analysis
- `entity_tags.pdf` - NER results

**Channel Intelligence**:
- `{channel}_messages.csv` - Channel messages
- `Adjacency List/{channel}.csv` - Forward mapping (Gephi format)
- `Source URLs/{channel}SourceURLs.csv` - Discovered channels
- `URLs/{channel}.csv` - Extracted URLs
- `census_{timestamp}.csv` - Subscriber counts

## Testing and Validation

### No Automated Tests
The codebase currently has no unit tests or integration tests.

**Recommendation**: Create pytest-based test suite with:
- Mock Telegram API responses
- Test data fixtures
- Integration tests for each module

### Manual Testing Checklist

Before code changes:
1. Test with valid Telegram credentials
2. Use test account (not primary account)
3. Test with small datasets first
4. Verify output files are created
5. Check CSV formatting
6. Validate PDF generation
7. Test error handling (invalid input)
8. Test FloodWaitError handling

## Security Considerations

### Credential Safety
- `details.py` is gitignored
- Credentials stored in plaintext (not encrypted)
- No environment variable support

**Best Practice**: Recommend environment variables for production

### Input Validation
- Limited sanitization of usernames/channels
- Potential path traversal vulnerability in directory creation
- No comprehensive input validation layer

**Recommendation**: Sanitize all user inputs before file operations

### API Safety
- Rate limiting implemented (REQUEST_DELAY)
- FloodWaitError handling in place
- Recommendation to use burner/sock puppet account

## Development Guidelines

### When Modifying Code

1. **Preserve async/await patterns** - All Telegram operations must be async
2. **Maintain rate limiting** - Don't remove REQUEST_DELAY
3. **Keep output structure** - Use Collection/ directory structure
4. **Handle errors gracefully** - Try/except for API errors
5. **Document changes** - Update relevant documentation
6. **Test thoroughly** - Manual testing required (no automated tests)

### Code Style

- Follow PEP 8 where possible (code is somewhat inconsistent)
- Use descriptive variable names
- Add comments for complex regex patterns
- Use colorama for user-facing messages (Fore.CYAN for prompts, Fore.RED for errors)

### Adding New Analysis Features

1. Read from existing CSV files in Collection/
2. Use pandas for data manipulation
3. Generate PDF with reportlab or visualization with matplotlib
4. Save to user directory
5. Include source citations in reports

## Typical User Workflow

Recommended sequence for investigating a target:

1. **Setup** (first time): `python3 setup.py`
2. **Get profile**: launcher → Option 1 (userdetails.py)
3. **Reconnaissance**: launcher → Option 2 (recon.py)
4. **Collect messages**: launcher → Option 4 (usermultiscraper.py)
5. **Network analysis**: launcher → Option 9 (network.py)
6. **Extract selectors**: launcher → Option 10 (selector.py)
7. **GPS analysis**: launcher → Option 11 (metadata.py) - if media downloaded
8. **Temporal analysis**: launcher → Option 12 (frequency.py)
9. **NER extraction**: launcher → Option 13 (ner.py)
10. **Ideological indicators**: launcher → Option 15 (indicators.py)
11. **Threat assessment**: launcher → Option 16 (assessment.py)

## External Resources

- **Telegram API Docs**: https://core.telegram.org/api
- **Telethon Docs**: https://docs.telethon.dev/
- **spaCy Docs**: https://spacy.io/
- **NetworkX Docs**: https://networkx.org/
- **Gephi** (for network visualization): https://gephi.org/

## Useful Commands

### Setup
```bash
# Install dependencies
pip3 install -r requirements.txt

# Download spaCy model
python3 -m spacy download en_core_web_sm

# Initial configuration
python3 setup.py
```

### Running
```bash
# Main launcher
python3 launcher.py

# Individual scripts
python3 userdetails.py
python3 usermultiscraper.py
# etc.
```

### Applying Patches
```bash
# Apply a patch
cd /path/to/Telerecon
patch -p1 < patches/patch_usermultiscraper.patch
```

### Merging Channel Data
```bash
# Combine adjacency lists
cd "Adjacency List"
cat *.csv > combined_network.csv

# Combine and deduplicate URLs
cd "../URLs"
cat *.csv | sort | uniq > all_urls.csv
```

## Support and Attribution

**Original Author**: sockysec
**Inspiration**: Jordan Wildon's Telegram Scraper
**License**: MIT
**Repository**: https://github.com/sockysec/Telerecon

## For Claude Code Specifically

### What You Can Help With
✅ Analyzing code structure and architecture
✅ Identifying bugs and security issues
✅ Suggesting improvements and best practices
✅ Writing documentation
✅ Creating test cases
✅ Reviewing code for vulnerabilities
✅ Explaining how modules work
✅ Helping with Python/async debugging

### What to Be Cautious About
⚠️ This is OSINT/security research software
⚠️ Should only be used for authorized investigations
⚠️ Respect Telegram Terms of Service
⚠️ Recommend using test/burner accounts
⚠️ Consider legal and ethical implications

### How to Assist Effectively

1. **Understand context**: This is for security research, not malicious use
2. **Preserve functionality**: Don't break existing features when suggesting changes
3. **Consider async patterns**: All Telegram operations must remain async
4. **Respect rate limits**: Don't suggest removing delays
5. **Maintain compatibility**: Keep Python 3.7+ compatibility
6. **Test suggestions**: Provide testable code examples
7. **Document changes**: Include comments and docstrings

## Quick Reference

| Task | File | Key Function |
|------|------|--------------|
| Get user info | userdetails.py | get_user_information() |
| Scrape messages | usermultiscraper.py | scrape_user_messages() |
| Network graph | network.py | create_network_graph() |
| Extract PII | selector.py | extract_sentences() |
| GPS extraction | metadata.py | extract_gps() |
| Temporal analysis | frequency.py | create_visualizations() |
| NER | ner.py | extract_entities() |
| Threat assessment | assessment.py | extract_sentences() |

---

**Last Updated**: 2025-11-17
**Documentation Version**: 1.0
**For**: Claude Code and AI Assistant Integration
