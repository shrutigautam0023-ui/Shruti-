import json
from datetime import datetime

def convert_iso_to_milliseconds(iso_string):
    # IMPLEMENT: Add conversion code here
    pass

def convert_milliseconds_to_iso(milliseconds):
    # IMPLEMENT: Add conversion code here
    pass

# Read your data files
# Convert timestamps
# Output in the correct format 
from datetime import datetime

# ISO string to milliseconds
iso_time = "2020-02-25T00:02:43.000Z"
dt = datetime.fromisoformat(iso_time.replace('Z', '+00:00'))
milliseconds = int(dt.timestamp() * 1000)
For converting milliseconds to ISO format:
from datetime import datetime

# Milliseconds to ISO string
milliseconds = 1582588963000
dt = datetime.fromtimestamp(milliseconds / 1000)
iso_time = dt.isoformat() + 'Z'
