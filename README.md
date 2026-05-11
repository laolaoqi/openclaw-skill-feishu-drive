# Feishu Cloud Drive Skill Pack

## Description
Feishu cloud storage file management. List, create, move, and delete files on Feishu Cloud Drive.

## Quick Install
```
openclaw skills enable feishu-drive
```

## Features
- List folder contents and subfolders
- Get file info
- Create folders
- Move files between folders
- Delete files

## Configuration
```yaml
channels:
  feishu:
    tools:
      drive: true
```

## Note
Bots have no root folder. User must share a folder with the bot first.

## License MIT