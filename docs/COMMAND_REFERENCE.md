# Telerecon Command Reference

**Quick Reference Guide with Usage Examples**

This document provides practical command-line usage examples for all Telerecon modules. For comprehensive technical details, see [claude.md](../claude.md).

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Setup & Configuration](#setup--configuration)
3. [Data Collection Commands](#data-collection-commands)
4. [Analysis Commands](#analysis-commands)
5. [Intelligence Commands](#intelligence-commands)
6. [Common Workflows](#common-workflows)
7. [Troubleshooting](#troubleshooting)

---

## Quick Start

### Installation

```bash
# Clone repository
git clone https://github.com/sockysec/Telerecon.git
cd Telerecon

# Install dependencies
pip install -r requirements.txt

# Install spaCy model (optional, for NER)
python3 -m spacy download en_core_web_sm

# Configure Telegram API
python3 setup.py

# Launch
python3 launcher.py
```

### First Run Example

```bash
$ python3 launcher.py

╔══════════════════════════════════════════════════════════╗
║                    TELERECON v1.0                        ║
║              Telegram OSINT Framework                    ║
╚══════════════════════════════════════════════════════════╝

Select an option:
1.  Get user information
2.  Check user activity across a list of channels
3.  Collect user messages from a target channel
4.  Collect user messages from a list of target channels
...

Enter option [1-16]: 1

Enter target username: exampleuser
```

---

## Setup & Configuration

### Obtaining Telegram API Credentials

#### Step 1: Create Telegram Application

1. Visit: https://my.telegram.org
2. Log in with your phone number
3. Click "API Development Tools"
4. Fill out the form:
   - **App title:** Telerecon
   - **Short name:** telerecon
   - **Platform:** Other
   - **Description:** OSINT research tool
5. Submit and copy your credentials:
   - **api_id** (numeric, e.g., 12345678)
   - **api_hash** (32-character hex string)

#### Step 2: Run Setup

```bash
$ python3 setup.py

Enter your API ID: 12345678
Enter your API Hash: abcdef1234567890abcdef1234567890
Enter your phone number (with country code): +1234567890

Configuration saved to details.py
```

**Generated `details.py`:**
```python
api_id = '12345678'
api_hash = 'abcdef1234567890abcdef1234567890'
phone = '+1234567890'
```

#### Security Recommendations

```bash
# Protect credentials
chmod 600 details.py
chmod 600 *.session

# Add to .gitignore
echo "details.py" >> .gitignore
echo "*.session" >> .gitignore
```

---

## Data Collection Commands

### 1. Get User Information (userdetails.py)

**Purpose:** Retrieve comprehensive user profile

**Menu Option:** 1

**Usage:**
```
Enter option: 1
Enter target username: johndoe
```

**Input Formats:**
- `johndoe` (without @)
- `@johndoe` (with @)
- User ID: `123456789`

**Output:**
```
Collection/johndoe/
├── johndoe_userdetails.txt
└── johndoe_profile.jpg
```

**Example Output (userdetails.txt):**
```
Username: johndoe
User ID: 123456789
First Name: John
Last Name: Doe
Bio: Researcher | Tech enthusiast
Phone: +1234567890
Bot: False
Verified: False
Restricted: False
Last Seen: 2024-01-15 14:30:00
```

**Use Case:**
```bash
# Initial reconnaissance on suspect
Option 1 → Enter: johndoe
# Review profile details and last activity
```

---

### 2. Check User Activity (recon.py)

**Purpose:** Reconnaissance across channel list

**Menu Option:** 2

**Usage:**
```
Enter option: 2
Enter target username: johndoe
Enter channel list file path: /path/to/channels.txt
```

**Channel List Format (channels.txt):**
```
https://t.me/channel1
https://t.me/channel2
@channel3
channel4
```

**Output:**
```
Collection/johndoe/johndoe_Activity.csv
```

**Example Output CSV:**
```csv
Channel,Message Count
https://t.me/channel1,145
https://t.me/channel2,23
https://t.me/channel3,0
```

**Interactive Prompt:**
```
Found 145 messages in channel1
Do you want to scrape these messages? (yes/no): yes
Scraping messages...
```

**Use Case:**
```bash
# Quick scan to find where user is most active
Option 2 → johndoe → channels.txt
# Review CSV to prioritize targets
# Optionally scrape during recon
```

---

### 3. Collect User Messages - Single Channel (userscraper.py)

**Purpose:** Scrape all messages from one user in one channel

**Menu Option:** 3

**Usage:**
```
Enter option: 3
Enter target username: johndoe
Enter target channel: extremistchannel
```

**Progress Output:**
```
Connecting to Telegram...
Connected as +1234567890
Processing channel: extremistchannel
Processed 10 messages...
Processed 20 messages...
Processed 30 messages...
Complete! Scraped 47 messages from johndoe
```

**Outputs:**
```
Collection/johndoe/
├── johndoe_messages.csv
├── johndoe_network.csv
└── johndoe_media/
    ├── photo_20240115_143000.jpg
    ├── photo_20240115_150000.jpg
    └── video_20240115_160000.mp4
```

**Messages CSV Format:**
```csv
Message ID,Message,Date
123456789,"This is a sample message",2024-01-15 14:30:00
123456790,"Another message with content",2024-01-15 15:00:00
```

**Network CSV Format:**
```csv
user_id,reply_to_user,count
123456789,987654321,5
123456789,111222333,3
```

**Use Case:**
```bash
# Focused collection from specific channel
Option 3 → johndoe → extremistchannel
# Wait for completion
# Review messages.csv for content
```

---

### 4. Collect User Messages - Multiple Channels (usermultiscraper.py)

**Purpose:** Aggregate messages across many channels

**Menu Option:** 4

**Usage:**
```
Enter option: 4
Enter target username: johndoe
Enter channel list file path: /path/to/channels.txt
```

**Progress Output:**
```
Processing channel 1/10: channel1
Scraped 45 messages
Processing channel 2/10: channel2
Scraped 23 messages
Processing channel 3/10: channel3
Scraped 0 messages (user not active)
...
Complete! Total messages: 347 across 10 channels
```

**Outputs:**
Same structure as userscraper.py, but aggregated data

**Performance:**
- Rate: ~1 message/second (REQUEST_DELAY)
- Example: 1000 messages ≈ 17 minutes
- 10,000 messages ≈ 3 hours

**Use Case:**
```bash
# Comprehensive user message archive
Option 4 → johndoe → channels.txt
# Let run (may take hours for large datasets)
# Get complete communication history
```

---

### 5. Scrape Complete Channel (channelscraper.py)

**Purpose:** Archive entire channel (not user-specific)

**Menu Option:** 5

**Usage:**
```
Enter option: 5
Enter target channel: newsagency
Enter message limit (or press Enter for all): 1000
```

**Output:**
```
newsagency_complete.csv (all messages from all users)
```

**CSV Format:**
```csv
Message ID,User,Message,Date
123456789,user1,"Message content",2024-01-15 14:30:00
123456790,user2,"Another message",2024-01-15 14:31:00
```

**Use Case:**
```bash
# Monitor entire channel for keywords/activity
Option 5 → newsagency → [Enter for all]
# Get complete channel archive
# Process with grep/scripts for analysis
```

---

### 6. Extract URLs from Channel (urlscraper.py)

**Purpose:** Discover linked Telegram channels

**Menu Option:** 6

**Usage:**
```
Enter option: 6
Enter target channel: seedchannel
```

**Output:**
```
URLs/seedchannel.csv
```

**Example Output:**
```csv
URL
https://t.me/discovered_channel1
https://t.me/discovered_channel2
https://t.me/user123
t.me/channel3
```

**Use Case:**
```bash
# Network expansion - find related channels
Option 6 → seedchannel
# Review URLs/seedchannel.csv
# Add discovered channels to investigation
```

---

### 7. Map Forward Relationships - Single Channel (channels.py)

**Purpose:** Analyze message forwarding patterns

**Menu Option:** 7

**Usage:**
```
Enter option: 7
Enter target channel: aggregator_channel
```

**Outputs:**
```
Adjacency List/aggregator_channel_forwards.csv
Source URLs/aggregator_channelSourceURLs.csv
```

**Adjacency List Format (for Gephi):**
```csv
source_channel,target_channel,weight
original_channel1,aggregator_channel,25
original_channel2,aggregator_channel,15
original_channel3,aggregator_channel,8
```

**Use Case:**
```bash
# Understand information sources
Option 7 → aggregator_channel
# Import CSV to Gephi for network visualization
# Identify key information sources
```

---

### 8. Map Forward Relationships - Multiple Channels (channellist.py)

**Purpose:** Large-scale network mapping

**Menu Option:** 8

**Usage:**
```
Enter option: 8
Enter channel list file path: /path/to/channels.txt
```

**Outputs:**
```
Adjacency List/
├── channel1_forwards.csv
├── channel2_forwards.csv
└── channel3_forwards.csv

Source URLs/
├── channel1SourceURLs.csv
├── channel2SourceURLs.csv
└── channel3SourceURLs.csv
```

**Gephi Import:**
```
1. Open Gephi
2. File → Import Spreadsheet
3. Select aggregated adjacency CSV
4. Graph type: Directed
5. Source column: source_channel
6. Target column: target_channel
7. Weight column: weight
8. Run ForceAtlas2 layout
9. Analyze community structure
```

**Use Case:**
```bash
# Map entire information ecosystem
Option 8 → ecosystem_channels.txt
# Aggregate all CSVs
# Import to Gephi for macro analysis
```

---

### 9. Subscriber Census (census.py)

**Purpose:** Track channel audience sizes

**Menu Option:** 14

**Usage:**
```
Enter option: 14
Enter channel list file path: /path/to/channels.txt
```

**Output:**
```
census_results.csv
```

**Example Output:**
```csv
Channel,Subscribers
https://t.me/bigchannel,150000
https://t.me/mediumchannel,25000
https://t.me/smallchannel,1500
```

**Technical Note:**
Web scraping (no authentication needed), parses public t.me preview pages

**Use Case:**
```bash
# Assess community sizes
Option 14 → channels.txt
# Review for audience metrics
# Track growth over time (repeat weekly)
```

---

## Analysis Commands

### 10. Social Network Visualization (network.py)

**Purpose:** Map user interaction networks

**Menu Option:** 9

**Prerequisites:**
- Must have `{username}_network.csv` from scraping

**Usage:**
```
Enter option: 9
Enter target username: johndoe
```

**Input File:**
```
Collection/johndoe/johndoe_network.csv
```

**Output:**
```
Collection/johndoe/johndoe_network_visualization.png
```

**Visualization Features:**
- Nodes: Users in network
- Edges: Reply relationships
- Labels: Usernames
- Edge labels: Interaction counts
- Layout: Spring (organic positioning)
- Resolution: 400 DPI

**Interpretation:**
- Node clusters: Close associates
- Edge thickness: Relationship strength
- Isolated nodes: Peripheral contacts

**Use Case:**
```bash
# After scraping user messages
Option 9 → johndoe
# Open PNG to identify key associates
# Investigate high-interaction nodes
```

---

### 11. Temporal Pattern Analysis (frequency.py)

**Purpose:** Behavioral pattern visualization

**Menu Option:** 12

**Prerequisites:**
- Must have `{username}_messages.csv`

**Usage:**
```
Enter option: 12
Enter target username: johndoe
Enter timezone (e.g., 'America/New_York'): Europe/Berlin
```

**Common Timezones:**
```
America/New_York     (US Eastern)
America/Los_Angeles  (US Pacific)
America/Chicago      (US Central)
Europe/London        (UK)
Europe/Berlin        (Germany)
Europe/Moscow        (Russia)
Asia/Shanghai        (China)
Asia/Dubai           (UAE)
UTC                  (Universal)
```

**Output:**
```
Collection/johndoe/visualization_report_johndoe.pdf
```

**Report Contents (4 pages):**

1. **Hourly Pattern (Bar Chart)**
   - X-axis: Hours 0-23
   - Y-axis: Message count
   - Shows peak activity times

2. **Daily Trend (Line Chart)**
   - X-axis: Date
   - Y-axis: Messages per day
   - Shows activity consistency

3. **Weekly Pattern (Bar Chart)**
   - X-axis: Monday-Sunday
   - Y-axis: Message count
   - Shows routine schedule

4. **Monthly Pattern (Bar Chart)**
   - X-axis: Day 1-31
   - Y-axis: Message count
   - Shows monthly cycles

**Interpretation Examples:**
```
Hourly peak at 14:00-16:00 → Afternoon posting
Weekday-only activity → Work-related account
Monthly spike on 1st → Paycheck correlation
Consistent daily volume → Automated posting?
```

**Use Case:**
```bash
# Pattern-of-life analysis
Option 12 → johndoe → America/New_York
# Review PDF for behavioral insights
# Identify timezone, sleep schedule, routines
```

---

### 12. Named Entity Recognition (ner.py)

**Purpose:** Extract persons, organizations, locations

**Menu Option:** 13

**Prerequisites:**
- `{username}_messages.csv`
- spaCy model installed: `python3 -m spacy download en_core_web_sm`

**Usage:**
```
Enter option: 13
Enter target username: johndoe
```

**Output:**
```
Collection/johndoe/entity_tags.pdf
```

**Entity Categories:**

1. **PERSON** - Individual names
   ```
   • John Smith - Source: https://t.me/channel/123
   • Jane Doe - Source: https://t.me/channel/456
   ```

2. **ORG** - Organizations
   ```
   • Acme Corporation - Source: https://t.me/channel/789
   • FBI - Source: https://t.me/channel/101
   ```

3. **GPE** - Geopolitical entities
   ```
   • New York - Source: https://t.me/channel/112
   • Russia - Source: https://t.me/channel/131
   ```

4. **DATE** - Temporal references
   ```
   • January 15, 2024 - Source: https://t.me/channel/415
   • next Tuesday - Source: https://t.me/channel/161
   ```

**Use Case:**
```bash
# Extract intelligence leads
Option 13 → johndoe
# Review entity_tags.pdf
# Investigate mentioned persons/orgs
# Map locations, verify dates
```

---

### 13. GPS Metadata Extraction (metadata.py)

**Purpose:** Extract geolocation from images

**Menu Option:** 11

**Prerequisites:**
- Media files in `Collection/{username}/{username}_media/`

**Usage:**
```
Enter option: 11
Enter target username: johndoe
```

**Processing:**
```
Processing media files...
Found GPS data in 15/47 images
Generating map...
```

**Outputs:**
```
Collection/johndoe/
├── johndoe_gps_metadata.csv
└── johndoe_GPSmetadata_map.html
```

**CSV Format:**
```csv
File,Camera,Author,Datetime,GPS Coordinates
photo_001.jpg,Canon EOS 5D,John Doe,2024-01-15 12:00:00,"(40.7128, -74.0060)"
photo_002.jpg,iPhone 12,John Doe,2024-01-16 15:30:00,"(34.0522, -118.2437)"
```

**HTML Map Features:**
- Interactive Folium map
- Markers for each GPS location
- Popup with image filename and timestamp
- Clustering for nearby points
- Auto-zoom to bounds

**Use Case:**
```bash
# Geolocation intelligence
Option 11 → johndoe
# Open HTML map in browser
# Identify home/work locations
# Track movements, travel patterns
```

**Privacy Note:**
Modern smartphones often strip GPS from photos posted to social media. Best success with:
- Photos sent via Telegram (not compressed)
- Photos from older devices
- Professional camera images

---

## Intelligence Commands

### 14. Intelligence Selector Extraction (selector.py)

**Purpose:** Extract emails, phones, key phrases

**Menu Option:** 10

**Prerequisites:**
- `{username}_messages.csv`

**Usage:**
```
Enter option: 10
Enter target username: johndoe
```

**Extraction Categories:**

1. **Email Addresses**
   - Regex pattern matching
   - Validation with validate_email
   - Green highlighting in PDF

2. **Phone Numbers**
   - 7-15 digit sequences
   - International formats
   - Blue highlighting in PDF

3. **Key Phrases:**
   - **Family:** wife, husband, child, son, daughter, mother, father
   - **Location:** live in, from, address, city, moved to
   - **Employment:** work for, employed by, job at, company
   - **Identity:** my name is, call me, known as

**Output:**
```
Collection/johndoe/johndoe_keyphrase_report.pdf
```

**Example PDF Content:**
```
INTELLIGENCE SELECTORS REPORT
User: johndoe
Date: 2024-01-15

EMAILS FOUND (3):
• john.doe@example.com
  Source: https://t.me/channel/123
• contact@business.com
  Source: https://t.me/channel/456

PHONE NUMBERS (2):
• +1234567890
  Source: https://t.me/channel/789
• 555-0123
  Source: https://t.me/channel/101

KEY PHRASES (15):

FAMILY REFERENCES:
• "my wife Sarah and I went to..."
  Source: https://t.me/channel/112
• "taking my son to school..."
  Source: https://t.me/channel/131

LOCATION INDICATORS:
• "I live in Brooklyn, New York..."
  Source: https://t.me/channel/415
• "moved to Los Angeles last year..."
  Source: https://t.me/channel/161
```

**Customization:**
Edit `selector.py` to add custom phrases:
```python
family_words = ['wife', 'husband', 'child', 'son', 'daughter', ...]
location_words = ['live', 'from', 'address', 'city', ...]
employment_words = ['work', 'employed', 'job', ...]
```

**Use Case:**
```bash
# Extract actionable intelligence
Option 10 → johndoe
# Review PDF for contact info
# Follow up on family/location references
# Expand investigation based on leads
```

---

### 15. Ideological Profiling (indicators.py)

**Purpose:** Detect extremist rhetoric (7 categories)

**Menu Option:** 15

**Prerequisites:**
- `{username}_messages.csv`

**Usage:**
```
Enter option: 15
Enter target username: johndoe
```

**Seven Categories:**

1. **Racism/Hate Speech**
   - Slurs, derogatory terms
   - Hate group terminology

2. **White Identity Motivated Extremism**
   - White supremacist language
   - "Great Replacement" rhetoric
   - Identitarian terminology

3. **Faith Motivated Extremism**
   - Jihadist terminology
   - Crusader rhetoric
   - Religious extremism

4. **Conspiratorial Ideation**
   - QAnon references
   - Deep state language
   - Conspiracy theories

5. **Sovereign Citizen Ideology**
   - Legal fiction language
   - Admiralty law references
   - Anti-government rhetoric

6. **Involuntary Celibate (Incel) Terminology**
   - Manosphere jargon
   - Blackpill/redpill language
   - Misogynistic terms

7. **Dehumanizing Rhetoric**
   - Dehumanization language
   - Violence-adjacent rhetoric

**Output:**
```
Collection/johndoe/johndoe_ideologicalindicators_report.pdf
```

**Example PDF:**
```
IDEOLOGICAL INDICATORS REPORT
User: johndoe
Date: 2024-01-15

CATEGORY: White Identity Motivated Extremism (12 matches)

• "The great replacement is happening in..."
  Source: https://t.me/channel/123

• "We must preserve our heritage and..."
  Source: https://t.me/channel/456

CATEGORY: Conspiratorial Ideation (8 matches)

• "The deep state is controlling..."
  Source: https://t.me/channel/789

CATEGORY: Dehumanizing Rhetoric (5 matches)

• [Dehumanizing content]
  Source: https://t.me/channel/101
```

**Interpretation:**
- High match count → Strong ideological alignment
- Multiple categories → Eclectic belief system
- Zero matches → No extremist indicators (or evasive language)

**Known Issue:**
Arabic language indicators may not render correctly (encoding limitation)

**Use Case:**
```bash
# Radicalization assessment
Option 15 → johndoe
# Review all 7 categories
# Note severity and frequency
# Cross-reference with threat assessment
```

---

### 16. Threat Assessment (assessment.py)

**Purpose:** Evaluate capability and intent indicators

**Menu Option:** 16

**Prerequisites:**
- `{username}_messages.csv`

**Usage:**
```
Enter option: 16
Enter target username: johndoe
```

**Dual-Component Analysis:**

**Component 1: CAPABILITY INDICATORS**
Proximity search for weapon acquisition language
```
Weapon words: gun, rifle, explosive, ammunition, knife, bomb
Acquisition words: buy, get, acquire, obtain, purchase, need
Pattern: Words within 5 characters of each other
```

**Component 2: INTENT INDICATORS**
Direct threat language
```
Keywords: kill, attack, target, bomb, shoot, murder,
         assassinate, strike, destroy
```

**Output:**
```
Collection/johndoe/johndoe_threat_assessment.pdf
```

**Example PDF:**
```
THREAT ASSESSMENT REPORT
User: johndoe
Date: 2024-01-15

CAPABILITY INDICATORS (3 matches):

• "Looking to buy rifle for hunting..."
  Source: https://t.me/channel/123
  Analysis: Benign context (hunting)

• "Need to get ammunition before..."
  Source: https://t.me/channel/456
  Analysis: Potential concern

INTENT INDICATORS (1 match):

• "I want to attack the problem at its core..."
  Source: https://t.me/channel/789
  Analysis: Metaphorical usage (not literal threat)
```

**Interpretation Guidelines:**
- **Context matters:** Manual review essential
- **Metaphorical language:** Common false positives
- **Legitimate interests:** Hunting, security, collecting
- **True threats:** Specific, imminent, capability + intent

**Risk Matrix:**
```
High Capability + High Intent = CRITICAL
High Capability + Low Intent = MONITOR
Low Capability + High Intent = ASSESS
Low Capability + Low Intent = BASELINE
```

**Legal Considerations:**
Not a substitute for human analysis. Report credible threats to appropriate authorities.

**Use Case:**
```bash
# Final assessment for prioritization
Option 16 → johndoe
# Review both components
# Cross-reference with ideological indicators
# Make informed risk determination
```

---

## Common Workflows

### Workflow A: Initial User Investigation

**Objective:** Baseline profile on unknown user

**Steps:**
```bash
1. python3 launcher.py

2. Option 1 → Get user information
   Input: johndoe
   Output: Profile details, last seen, bio

3. Option 2 → Check activity across channels
   Input: johndoe, channels.txt
   Output: Activity counts per channel

4. Option 4 → Collect messages from active channels
   Input: johndoe, top_channels.txt (5-10 most active)
   Wait: ~30 mins for 1000 messages

5. Option 9 → Network visualization
   Input: johndoe
   Output: Social network PNG

6. Option 12 → Temporal analysis
   Input: johndoe, America/New_York
   Output: 4-page frequency PDF

7. Option 13 → Named entities
   Input: johndoe
   Output: NER PDF

DELIVERABLES:
✓ User profile
✓ Activity summary
✓ Message archive (CSV)
✓ Network graph (PNG)
✓ Temporal charts (PDF)
✓ Named entities (PDF)
```

**Time Estimate:** 1-3 hours (depending on message volume)

---

### Workflow B: Threat Assessment Package

**Objective:** Comprehensive threat evaluation

**Steps:**
```bash
1. Complete Workflow A (message collection)

2. Option 10 → Intelligence selectors
   Input: johndoe
   Output: Selector PDF (emails, phones, locations)

3. Option 15 → Ideological indicators
   Input: johndoe
   Output: 7-category profiling PDF

4. Option 16 → Threat assessment
   Input: johndoe
   Output: Capability/intent PDF

5. Option 11 → GPS metadata (if media available)
   Input: johndoe
   Output: Geolocation map HTML

DELIVERABLES:
✓ Complete investigation package
✓ Threat assessment report
✓ Ideological profile
✓ Intelligence selectors
✓ Geolocation data
✓ Supporting context

ANALYSIS:
• Review all PDFs
• Cross-reference findings
• Note correlations (location + capability, etc.)
• Assess overall risk level
• Document conclusions
```

**Time Estimate:** 30-60 minutes (after data collection)

---

### Workflow C: Network Expansion

**Objective:** Map broader community ecosystem

**Steps:**
```bash
1. Start with seed channels (known targets)

2. Option 6 → Extract URLs (for each seed)
   Input: seed_channel_1
   Output: URLs/seed_channel_1.csv
   Repeat for all seed channels

3. Compile discovered channels
   $ cat URLs/*.csv > discovered_channels.txt
   $ sort -u discovered_channels.txt > unique_channels.txt

4. Option 14 → Subscriber census
   Input: unique_channels.txt
   Output: census_results.csv

5. Option 8 → Forward relationship mapping
   Input: unique_channels.txt
   Output: Multiple adjacency CSVs

6. Aggregate adjacency lists
   $ cat "Adjacency List"/*.csv > full_network.csv

7. Import to Gephi
   • Load full_network.csv
   • Run ForceAtlas2
   • Apply modularity (community detection)
   • Export visualization

8. Identify high-value targets
   • High betweenness centrality
   • Community hubs
   • Large channels

9. Repeat Workflow A for top users

DELIVERABLES:
✓ Expanded channel directory
✓ Network graph (Gephi)
✓ Community structure analysis
✓ Prioritized target list
```

**Time Estimate:** 4-8 hours (depending on network size)

---

### Workflow D: Ongoing Monitoring

**Objective:** Track user activity over time

**Setup:**
```bash
# Week 1
Option 4 → johndoe → channels.txt
Save: Collection/johndoe/week1_messages.csv

# Week 2
Option 4 → johndoe → channels.txt
Save: Collection/johndoe/week2_messages.csv

# Compare
$ diff week1_messages.csv week2_messages.csv > new_messages.csv
```

**Delta Analysis:**
```bash
# Process only new messages
$ grep -Fxvf week1_messages.csv week2_messages.csv > delta.csv

# Run analyses on delta
# Look for behavioral changes, new themes, escalation
```

**Automated Monitoring (Future):**
```bash
# Cron job (daily scraping)
0 2 * * * python3 /path/to/usermultiscraper.py johndoe channels.txt

# Alert on keyword matches
$ grep -E "(threat|weapon|attack)" Collection/johndoe/johndoe_messages.csv | \
  mail -s "Keyword Alert: johndoe" analyst@example.com
```

---

## Troubleshooting

### Common Issues

#### Issue: FloodWaitError

**Symptom:**
```
FloodWaitError: A wait of 300 seconds is required
```

**Cause:** Rate limiting from Telegram API

**Solution:**
- Wait the specified time (automatic in code)
- Don't reduce REQUEST_DELAY below 1 second
- Consider longer delays for large scrapes

**Prevention:**
```python
# In module files, increase delay:
REQUEST_DELAY = 2  # Instead of 1
```

---

#### Issue: "User not found"

**Symptom:**
```
Error: Username johndoe not found
```

**Causes:**
1. Username misspelled
2. User deleted account
3. User changed username
4. Privacy settings

**Solutions:**
- Verify username on Telegram app
- Try with @ prefix: `@johndoe`
- Try user ID if known: `123456789`
- Check if account still exists

---

#### Issue: "Permission denied" or "Channel is private"

**Symptom:**
```
Error: Cannot access private channel
```

**Cause:** Invite-only or private channel

**Solution:**
- Join channel with your account first
- Use account that has access
- Respect privacy settings (do not attempt bypass)

---

#### Issue: spaCy model not found (NER)

**Symptom:**
```
OSError: Can't find model 'en_core_web_sm'
```

**Solution:**
```bash
python3 -m spacy download en_core_web_sm
```

**Alternative languages:**
```bash
python3 -m spacy download de_core_news_sm  # German
python3 -m spacy download es_core_news_sm  # Spanish
python3 -m spacy download fr_core_news_sm  # French
```

---

#### Issue: No GPS data found

**Symptom:**
```
Processed 47 images, found GPS in 0 files
```

**Causes:**
1. Images from social media (GPS stripped)
2. Modern smartphones (privacy features)
3. Screenshots (no camera metadata)

**Solutions:**
- Focus on images sent directly via Telegram
- Look for older photos (pre-2020)
- Try professional camera images
- Check EXIF manually: `exiftool photo.jpg`

---

#### Issue: PDF encoding errors (Arabic text)

**Symptom:**
Arabic characters display as boxes/gibberish in PDF

**Cause:** ReportLab font limitations

**Workaround:**
- Review CSV directly for Arabic content
- Use alternative PDF library (future enhancement)
- Transliterate to English

---

#### Issue: Slow performance

**Symptom:**
Scraping very slow (>2 sec/message)

**Causes:**
1. Network latency
2. Large media downloads
3. System resources

**Solutions:**
```bash
# Check network
ping -c 5 149.154.167.50  # Telegram DC

# Monitor resources
htop  # Check CPU/RAM

# Disable media downloads (manual code edit)
# In scraper modules, comment out:
# await client.download_media(message, ...)

# Use SSD for better I/O
```

---

#### Issue: Session expired

**Symptom:**
```
Error: Session file is corrupted or expired
```

**Solution:**
```bash
# Remove session file
rm *.session

# Re-run setup
python3 setup.py

# Re-authenticate via SMS code
```

---

### Getting Help

**Error Logs:**
Check console output for specific error messages

**Debug Mode:**
Add to module files for verbose output:
```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

**Community Support:**
- GitHub Issues: https://github.com/sockysec/Telerecon/issues
- Telegram API docs: https://docs.telethon.dev/

---

## Advanced Tips

### Batch Processing

**Process multiple users:**
```bash
#!/bin/bash
# batch_scrape.sh

users=("user1" "user2" "user3")
channels="channels.txt"

for user in "${users[@]}"; do
  echo "Processing $user..."
  # Note: Requires automated input (future enhancement)
  # Currently manual operation required
done
```

---

### Custom Key Phrases

**Edit selector.py:**
```python
# Line ~30
family_words = [
    'wife', 'husband', 'child', 'son', 'daughter',
    'mother', 'father', 'brother', 'sister',
    # Add custom:
    'partner', 'spouse', 'kid', 'cousin'
]

location_words = [
    'live', 'from', 'address', 'city', 'moved',
    # Add custom:
    'residing', 'located', 'neighborhood', 'street'
]
```

**Save and re-run Option 10**

---

### Data Export

**CSV to Excel:**
```bash
# Using Python
python3 -c "
import pandas as pd
df = pd.read_csv('Collection/johndoe/johndoe_messages.csv')
df.to_excel('johndoe_messages.xlsx', index=False)
"
```

**CSV to JSON:**
```bash
python3 -c "
import pandas as pd
df = pd.read_csv('Collection/johndoe/johndoe_messages.csv')
df.to_json('johndoe_messages.json', orient='records', indent=2)
"
```

---

### Network Analysis in Gephi

**Import Steps:**
1. Open Gephi
2. File → Import Spreadsheet
3. Select: `Adjacency List/channel_forwards.csv`
4. Import as: Edges table
5. Graph type: Directed
6. Create missing nodes: Yes

**Analysis:**
1. Layout → ForceAtlas2 (run until stable)
2. Statistics → Modularity (community detection)
3. Statistics → Betweenness Centrality
4. Appearance → Nodes → Partition → Modularity Class (color communities)
5. Appearance → Nodes → Ranking → Betweenness (size by importance)

**Export:**
1. Preview → Settings (adjust labels, colors)
2. Export: SVG/PNG/PDF

---

### Timezone Reference

**Common Timezone Strings:**
```
US:
  America/New_York
  America/Chicago
  America/Denver
  America/Los_Angeles
  America/Anchorage

Europe:
  Europe/London
  Europe/Paris
  Europe/Berlin
  Europe/Moscow
  Europe/Istanbul

Asia:
  Asia/Dubai
  Asia/Karachi
  Asia/Kolkata
  Asia/Shanghai
  Asia/Tokyo

Other:
  Australia/Sydney
  America/Sao_Paulo
  Africa/Cairo
  UTC
```

**Find your timezone:**
```bash
timedatectl  # Linux
# Or: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
```

---

## Performance Benchmarks

**Message Scraping:**
- Rate: 1-2 messages/second
- 1,000 messages: ~15-30 minutes
- 10,000 messages: ~3-5 hours
- 100,000 messages: ~30-50 hours

**Analysis (post-collection):**
- Network visualization: 10-30 seconds
- Frequency analysis: 30-60 seconds
- NER: 1-5 minutes (depends on message count)
- Selector extraction: 30-90 seconds
- Indicator analysis: 30-90 seconds

**Storage:**
- Messages CSV: ~1 KB per message (average)
- 10,000 messages: ~10 MB
- Media: 500 KB - 2 MB per photo
- 100 photos: ~50-200 MB

---

## Legal & Ethical Guidelines

### Authorization Required

✓ **Authorized Use:**
- Law enforcement with warrant
- Security research (authorized)
- Academic research (IRB approved)
- Corporate security (employment context)
- Personal data (your own accounts)

✗ **Unauthorized Use:**
- Stalking or harassment
- Corporate espionage
- Unauthorized surveillance
- Privacy violations
- Terms of Service violations

### Data Handling

**Best Practices:**
1. Encrypt collected data
2. Limit access (need-to-know)
3. Secure storage (encrypted drives)
4. Data retention policy
5. Audit logging
6. Secure deletion when complete

**Legal Compliance:**
- GDPR (EU)
- CCPA (California)
- CFAA (US Federal)
- Local cybercrime laws
- Platform Terms of Service

---

## Quick Reference Card

### Most Common Operations

```
┌─────────────────────────────────────────────────┐
│ TELERECON QUICK REFERENCE                       │
├─────────────────────────────────────────────────┤
│ Setup                                           │
│   python3 setup.py          Configure API      │
│   python3 launcher.py       Launch menu        │
├─────────────────────────────────────────────────┤
│ Collection                                      │
│   Option 1  Get user info                      │
│   Option 2  Activity check                     │
│   Option 4  Multi-channel scrape               │
│   Option 11 GPS extraction                     │
├─────────────────────────────────────────────────┤
│ Analysis                                        │
│   Option 9  Network graph                      │
│   Option 12 Temporal patterns                  │
│   Option 13 Named entities                     │
├─────────────────────────────────────────────────┤
│ Intelligence                                    │
│   Option 10 Selectors (email/phone)            │
│   Option 15 Ideological indicators             │
│   Option 16 Threat assessment                  │
├─────────────────────────────────────────────────┤
│ Outputs                                         │
│   Collection/{user}/                           │
│     ├─ *_messages.csv       Messages           │
│     ├─ *_network.csv        Interactions       │
│     ├─ *_media/             Downloaded files   │
│     └─ *.pdf                Reports            │
└─────────────────────────────────────────────────┘
```

---

**For comprehensive technical details, see [claude.md](../claude.md)**

**Last Updated:** 2024
