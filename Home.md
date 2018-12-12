As a reference, Found: http://u88.n24.queensu.ca/exiftool/forum/index.php?topic=7377.0
# Step 1
## Download Exiftool
# Step 2
## Command + Shift + .
to show/hide hidden files
# Step 3
The below code should be written to a '.config' file and saved in the root of the folder you'd like to apply your metadata tags.
You can change YOURTAG to whatever you'd Like

`
%Image::ExifTool::UserDefined = (
    'Image::ExifTool::XMP::xmp' => {
        # YOURTAG tag (simple string, no checking, we specify the name explicitly so it stays all uppercase)
        YOURTAG => { Name => 'BRAND' },
'Image::ExifTool::XMP::xmp' => {
        # YOURTAG2 tag (simple string, no checking, we specify the name explicitly so it stays all uppercase)
        YOURTAG2 => { Name => 'BRAND' },
    },
);

1;
`

# Step 4
Direct terminal to folder using CD command and dragging folder onto terminal, pressing enter.

# Step 5
Paste the following command
`exiftool -config .config -xmp-xmp:YOURTAG="what the contents should be" -xmp-xmp:YOURTAG2="what the contents should be" .`

# Step 6
next steps should be to the .csv data import.
The bellow is using a csv to update all the Tags using a CSV (called testsheet.csv)
exiftool -config .config -csv="yourCSV.csv" . 
