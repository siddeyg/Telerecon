# Telerecon API Reference

## Module Reference Guide

This document provides detailed information about each Telerecon module, including parameters, outputs, and usage examples.

---

## User Intelligence Modules

### userdetails.py

**Purpose**: Retrieve comprehensive profile information for a Telegram user

**Inputs**:
- Target username (interactive prompt)

**Parameters**:
```python
identifier: str  # @username or user ID
```

**Outputs**:
- `Collection/{username}/{username}_userdetails.txt` - Text file with profile info
- `Collection/{username}/{username}_profile.jpg` - Profile picture (if available)

**Data Collected**:
- Username
- First Name
- Last Name
- User ID
- Phone Number (if visible)
- Bio/About
- Last Seen timestamp (with timezone)
- Online Status
- Common Chats count
- Profile Photo

**Example Usage**:
```bash
python3 userdetails.py
# Enter target @username: @exampleuser
```

**Exit Code**: Returns to launcher or exits

---

### recon.py

**Purpose**: Check target user activity across multiple channels

**Inputs**:
- Target username (interactive prompt)
- Channel list file path (CSV/TXT)

**Parameters**:
```python
target_user: str       # @username
channel_list: str      # Path to file with channel list
launch_scraper: bool   # Launch usermultiscraper after recon
```

**Outputs**:
- `Collection/{username}/{username}_Activity.csv`

**CSV Columns**:
- Channel
- Post Count

**Rate Limiting**: REQUEST_DELAY = 1 second

**Example Usage**:
```bash
python3 recon.py
# Enter target username: @exampleuser
# Enter channel list filename: channels.txt
# Launch multiscraper? (y/n): y
```

**Post-Execution Options**:
- Launch usermultiscraper for collection
- Return to launcher

---

### userscraper.py

**Purpose**: Scrape all messages from a target user in a single channel

**Inputs**:
- Target username
- Channel name/URL
- Media download option (y/n)

**Parameters**:
```python
target_user: str      # @username
channel_name: str     # Channel identifier
download_media: bool  # Download images/media
```

**Outputs**:
- `Collection/{username}/{username}_messages.csv`
- `Collection/{username}/{username}_network.csv`
- `Collection/{username}/{username}_media/` (if media download enabled)

**Message CSV Columns**:
- Text
- Date
- Username
- First Name
- Last Name
- User ID
- Views
- Message URL
- Channel
- Media

**Network CSV Columns**:
- Sender_Username
- Sender_FirstName
- Sender_LastName
- Sender_UserID
- Receiver_Username
- Receiver_FirstName
- Receiver_LastName
- Receiver_UserID
- Interaction_Type (always "reply")
- Timestamp

**Features**:
- Tracks reply interactions for network analysis
- Downloads media to subdirectory
- Progress indicator every 10 posts
- Rate limiting (1 second delay)

**Example Usage**:
```bash
python3 userscraper.py
# Enter target username: @exampleuser
# Enter channel: https://t.me/examplechannel
# Download media? (y/n): y
```

---

### usermultiscraper.py

**Purpose**: Scrape target user messages across multiple channels

**Inputs**:
- Target username
- Channel list file (CSV/TXT)
- Media download option

**Parameters**:
```python
target_user: str         # @username
target_list_filename: str  # Path to channel list
download_media: bool     # Download media files
```

**Outputs**:
- `Collection/{username}/{username}_messages.csv` (consolidated)
- `Collection/{username}/{username}_network.csv` (consolidated)
- `Collection/{username}/{username}_media/` (all channels)

**CSV Format**: Same as userscraper.py

**Features**:
- Consolidates messages from all channels into single CSV
- Aggregates network data across channels
- Per-channel progress reporting
- FloodWaitError handling

**Example Usage**:
```bash
python3 usermultiscraper.py
# Enter target @username: @exampleuser
# Enter channel list filename: targets.txt
# Download media? (y/n): n
```

**Note**: Fixed critical indentation bug in v2.1 patch

---

## Channel Intelligence Modules

### channelscraper.py

**Purpose**: Scrape all messages from a channel (not user-specific)

**Inputs**:
- Channel name/URL

**Parameters**:
```python
channel_name: str  # Channel identifier
```

**Outputs**:
- `Collection/{channel}/{channel}_messages.csv`

**CSV Columns**:
- Text
- Username
- First Name
- Last Name
- User ID
- Views
- Message URL

**Use Cases**:
- Channel monitoring
- Bulk message collection
- Content analysis

**Example Usage**:
```bash
python3 channelscraper.py
# Enter channel: https://t.me/newschannel
# Is this correct? (y/n): y
```

---

### channels.py

**Purpose**: Map forwarding relationships for a single channel

**Inputs**:
- Target channel name/URL

**Parameters**:
```python
channel_name: str  # Channel to analyze
```

**Outputs**:
- `Adjacency List/{channel}.csv` - Gephi-compatible format
- `Source URLs/{channel}SourceURLs.csv` - Discovered channels

**Adjacency List Format**:
- Source: Original channel
- Target: Receiving channel (where message was forwarded to)
- Weight: Number of forwards

**Source URLs Format**:
- Simple list of discovered channel URLs

**Features**:
- Network analysis optimized for Gephi
- Identifies information flow patterns
- URL deduplication

**Example Usage**:
```bash
python3 channels.py
# Enter channel: @propagandachannel
```

**Network Analysis Workflow**:
1. Import Adjacency List CSV to Gephi
2. Apply network layout algorithms
3. Identify central nodes and clusters
4. Export network visualization

---

### channellist.py

**Purpose**: Batch forward relationship mapping across multiple channels

**Inputs**:
- Channel list file (CSV/TXT)

**Parameters**:
```python
channel_list_filename: str  # Path to channel list
```

**Outputs**:
- `Adjacency List/{channel1}.csv`
- `Adjacency List/{channel2}.csv`
- ...
- `Source URLs/{channel1}SourceURLs.csv`
- `Source URLs/{channel2}SourceURLs.csv`
- ...

**Features**:
- Batch processing
- Individual output files per channel
- URL validation and sanitization
- Can be merged using shell commands

**Merging Output Example**:
```bash
cd "Adjacency List"
cat *.csv > combined_adjacency.csv

cd "../Source URLs"
cat *.csv | sort | uniq > combined_sources.csv
```

---

### urlscraper.py

**Purpose**: Extract all t.me URLs mentioned within a channel

**Inputs**:
- Target channel name/URL

**Parameters**:
```python
channel_name: str  # Channel to scrape
```

**Outputs**:
- `URLs/{channel}.csv`

**CSV Format**:
- Single column of t.me URLs
- Deduplicated

**Extraction Methods**:
- Regex parsing of message text
- Entity URL extraction (Telegram entities)

**Use Cases**:
- Build channel directories
- Discover related channels
- Network expansion

**Example Usage**:
```bash
python3 urlscraper.py
# Enter channel: @linkdirectory
```

---

### census.py

**Purpose**: Count subscribers across multiple channels

**Inputs**:
- Channel list file (CSV/TXT)

**Method**: Web scraping (BeautifulSoup) - NOT Telegram API

**Parameters**:
```python
channel_list_file: str  # Path to channel list
```

**Outputs**:
- `census_{timestamp}.csv`

**CSV Columns**:
- Channel Name
- Subscriber Count
- Timestamp

**Summary Statistics**:
- Total member count (sum)
- Timestamp of collection
- Timezone information

**Features**:
- No API authentication required
- Scrapes public Telegram preview pages
- Automatic retry for failed requests

**Limitations**:
- Does not account for member overlap
- May be rate-limited by Telegram web frontend
- Only works for public channels

**Example Usage**:
```bash
python3 census.py
# Enter channel list filename: targets.txt
```

---

## Analysis & Reporting Modules

### network.py

**Purpose**: Generate interaction network visualization from network CSV

**Inputs**:
- Target username

**Prerequisites**:
- Must have `{username}_network.csv` from userscraper/usermultiscraper

**Parameters**:
```python
target_username: str  # Username (with @)
```

**Outputs**:
- `Collection/{username}/{username}_network_visualization.png`

**Graph Properties**:
- **Nodes**: Users (labeled with name, username, UserID)
- **Edges**: Reply interactions (directed)
- **Edge Labels**: Interaction count
- **Layout**: Spring layout algorithm
- **Resolution**: 400 DPI

**Visualization Settings**:
```python
node_size = 1000
node_color = 'lightblue'
edge_color = 'gray'
font_size = 8
```

**Use Cases**:
- Identify close associates
- Visualize communication patterns
- Discover network clusters

**Example Usage**:
```bash
python3 network.py
# Enter target username (with @): @exampleuser
```

---

### selector.py

**Purpose**: Extract selectors, PII, and intelligence from messages

**Inputs**:
- Target username

**Prerequisites**:
- `{username}_messages.csv`

**Parameters**:
```python
target_username: str  # Username (with @)
target_phrases: list  # Customizable key phrases
```

**Outputs**:
- `Collection/{username}/{username}_keyphrase_report.pdf`

**Extraction Categories**:

1. **Potential Email Addresses** (Green highlights)
   - Regex: `\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,7}\b`
   - Validated using validate_email library
   - Shows full message context

2. **Potential Phone Numbers** (Blue highlights)
   - Regex: `\b\d{7,15}\b`
   - Matches 7-15 digit sequences
   - Shows full message context

3. **Other Content of Interest** (Red highlights)
   - Default phrases include:
     - Family references: "my wife", "my husband", "my children"
     - Location mentions: "where I live", "my hometown", "moved to"
     - Employment: "where I work", "my job", "work at"
     - Personal info: "my phone number", "my email", "my address"
     - Events: "got married", "my birthday", "born in"

**Customization**:
Edit `target_phrases` list in selector.py to add custom keywords

**Features**:
- Source URL citations for verification
- Color-coded highlights
- Context preservation
- URL removal from analysis (prevents false positives)

**Example Usage**:
```bash
python3 selector.py
# Enter target username (with @): @exampleuser
```

---

### metadata.py

**Purpose**: Extract EXIF/GPS metadata from downloaded media

**Inputs**:
- Target username

**Prerequisites**:
- Downloaded media in `{username}_media/` folder

**Parameters**:
```python
target_username: str  # Username (with @)
```

**Outputs**:
- `Collection/{username}/{username}_gps_metadata.csv`
- `Collection/{username}/{username}_GPSmetadata_map.html`

**CSV Columns**:
- Filename
- Author
- DateTime
- Camera Make
- Camera Model
- GPS Latitude
- GPS Longitude

**Map Features**:
- Interactive Folium map
- Marker clustering
- Auto-zoom to fit all locations
- Popup with image filename
- OpenStreetMap base layer

**EXIF Tags Extracted**:
- GPS coordinates (converted from DMS to decimal)
- DateTime Original
- Camera make/model
- Author/Artist
- Copyright information

**Use Cases**:
- Geolocation analysis
- Travel pattern identification
- Location verification
- Operational security assessment

**Example Usage**:
```bash
python3 metadata.py
# Enter target username (with @): @exampleuser
```

**Note**: Only processes images with EXIF data; skips videos and files without GPS

---

### frequency.py

**Purpose**: Temporal pattern analysis and visualization

**Inputs**:
- Target username
- Timezone (optional, defaults to system timezone)

**Prerequisites**:
- `{username}_messages.csv`

**Parameters**:
```python
target_username: str  # Username (with @)
custom_timezone: str  # e.g., "America/New_York", "UTC"
```

**Outputs**:
- `Collection/{username}/visualization_report_{username}.pdf`

**Visualizations** (4 graphs):

1. **Posting Frequency by Hour of Day**
   - X-axis: Hours (0-23)
   - Y-axis: Number of posts
   - Shows activity peaks

2. **Posting Frequency Over Time**
   - X-axis: Date
   - Y-axis: Number of posts
   - Shows daily activity timeline

3. **Posting Frequency by Day of Week**
   - X-axis: Day (Mon-Sun)
   - Y-axis: Number of posts
   - Shows weekly patterns

4. **Posting Frequency by Day of Month**
   - X-axis: Day (1-31)
   - Y-axis: Number of posts
   - Shows monthly patterns

**Features**:
- Timezone conversion support
- High-resolution plots
- Multi-page PDF report
- Pattern-of-life analysis

**Analysis Applications**:
- Identify sleep/wake patterns
- Detect work schedules
- Find anomalous activity
- Assess operational security practices

**Example Usage**:
```bash
python3 frequency.py
# Enter target username (with @): @exampleuser
# Enter timezone (or press Enter for local): Europe/London
```

---

### ner.py

**Purpose**: Named Entity Recognition extraction using spaCy

**Inputs**:
- Target username

**Prerequisites**:
- `{username}_messages.csv`
- spaCy model: `en_core_web_sm`

**Installation**:
```bash
python3 -m spacy download en_core_web_sm
```

**Parameters**:
```python
target_username: str  # Username (with @)
```

**Outputs**:
- `Collection/{username}/entity_tags.pdf`

**Entity Categories**:

1. **PERSON** - People names
   - Example: "John Smith", "Dr. Jane Doe"

2. **ORG** - Organizations
   - Example: "FBI", "Microsoft", "United Nations"

3. **GPE** - Geopolitical entities (locations)
   - Example: "New York", "France", "Middle East"

4. **DATE** - Dates and time expressions
   - Example: "January 2023", "last Tuesday", "2020"

**Text Preprocessing**:
- URL removal
- Special character cleaning
- Lowercase normalization for counting

**Output Format**:
- Sorted by frequency (descending)
- Entity type sections
- Count per entity
- PDF report

**Use Cases**:
- Identify associates and contacts
- Discover locations of interest
- Timeline construction
- Organization affiliations

**Example Usage**:
```bash
python3 ner.py
# Enter target username (with @): @exampleuser
```

---

### indicators.py

**Purpose**: Detect ideological indicators in messages

**Inputs**:
- Target username

**Prerequisites**:
- `{username}_messages.csv`

**Parameters**:
```python
target_username: str  # Username (with @)
```

**Outputs**:
- `Collection/{username}/{username}_ideologicalindicators_report.pdf`

**Detection Categories** (7):

1. **Racism / Hate Speech**
2. **White Identity Motivated Extremism**
3. **Faith Motivated Extremism** (includes Arabic phrases)
4. **Conspiratorial Ideation**
5. **Sovereign Citizen**
6. **Involuntary Celibate (Incel)**
7. **Dehumanizing Rhetoric**

**Features**:
- Regex pattern matching with word boundaries
- Case-insensitive search
- Red highlighting of phrases
- Source URL citations
- Sentence-level context

**Customization**:
Phrase lists are hardcoded in indicators.py - edit to customize

**Known Issue**:
Arabic language indicators may not render correctly in PDF

**Use Cases**:
- Extremism assessment
- Radicalization monitoring
- Content moderation
- Risk analysis

**Example Usage**:
```bash
python3 indicators.py
# Enter target username (with @): @exampleuser
```

**Note**: This tool is for research and investigative purposes only

---

### assessment.py

**Purpose**: Threat assessment for capability and violent intent

**Inputs**:
- Target username

**Prerequisites**:
- `{username}_messages.csv`

**Parameters**:
```python
target_username: str  # Username (with @)
```

**Outputs**:
- `Collection/{username}/{username}_threat_assessment.pdf`

**Assessment Components**:

### 1. Indicators of Capability

**Method**: Proximity search (within 5 characters)

**List 1 - Possession/Acquisition Verbs**:
- my, buy, buying, get, getting, got, have
- acquire, obtaining, procure, want to, going to
- own, license, certified, need, stolen, 3d print
- borrow, take

**List 2 - Weapons/Tools**:
- Firearms: gun, rifle, pistol, shotgun, AR-15, AK-47, Glock
- Ammunition: ammo, 9mm, .45, hollow point, buckshot
- Explosives: pipe bomb, grenade, IED, molotov, TNT
- Protection: kevlar, body armor, stab-proof vest
- Accessories: scope, silencer, suppressor, magazine

**Pattern**: Matches phrases like "buy gun", "my rifle", "getting ammo"

### 2. Indicators of Violent Intent

**Method**: Direct phrase matching

**Phrases** (120+):
- Direct threats: "will kill", "to murder", "should execute"
- Weapon actions: "to shoot", "will stab", "fucking shoot"
- Violent acts: "behead", "lynch", "strangle", "curb stomp"
- Attack indicators: "to attack", "take hostages", "to exterminate"
- Informal variants: "gonna kill", "gonna shoot", "gonna stab"

**Features**:
- Two separate sections in PDF
- Red highlighting
- Source citations
- Context preservation

**Use Cases**:
- Threat assessment
- Violence risk evaluation
- Investigative support
- Security monitoring

**Example Usage**:
```bash
python3 assessment.py
# Enter target username (with @): @exampleuser
```

**Fixed Bug**: Missing comma in list (v2.1 patch)

---

## Configuration Files

### details.py

**Generated By**: setup.py

**Contents**:
```python
apiID = "12345678"
apiHash = "abcdef1234567890"
number = "+1234567890"
```

**Security**:
- Should be in .gitignore
- Contains sensitive credentials
- Required by all modules

---

## Common Parameters

### Rate Limiting

**Default Delay**:
```python
REQUEST_DELAY = 1  # seconds
```

**Used By**:
- userscraper.py
- usermultiscraper.py
- recon.py
- Other collection modules

**Purpose**: Avoid Telegram FloodWaitError

### Error Handling

**FloodWaitError**:
```python
except errors.FloodWaitError as fwe:
    print(f"Waiting for {fwe.seconds} seconds...")
    await asyncio.sleep(fwe.seconds)
```

**Permission Errors**:
```python
except errors.UsernameNotOccupiedError:
    print(f"User not found")
```

---

## Output File Reference

| Module | Output Type | Location |
|--------|-------------|----------|
| userdetails | TXT, JPG | Collection/{user}/ |
| recon | CSV | Collection/{user}/ |
| userscraper | CSV (2) | Collection/{user}/ |
| usermultiscraper | CSV (2), Media | Collection/{user}/ |
| channelscraper | CSV | Collection/{channel}/ |
| channels | CSV (2) | Adjacency List/, Source URLs/ |
| channellist | CSV (multiple) | Adjacency List/, Source URLs/ |
| urlscraper | CSV | URLs/ |
| census | CSV | root/ |
| network | PNG | Collection/{user}/ |
| selector | PDF | Collection/{user}/ |
| metadata | CSV, HTML | Collection/{user}/ |
| frequency | PDF | Collection/{user}/ |
| ner | PDF | Collection/{user}/ |
| indicators | PDF | Collection/{user}/ |
| assessment | PDF | Collection/{user}/ |

---

*API Reference Version: 1.0*
*Last Updated: 2025-11-17*
