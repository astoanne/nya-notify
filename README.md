# nya-notify

a tiny cat meow notification for [Claude Code](https://claude.ai/code).

because why should your terminal sound boring when claude is done thinking?

## what it does

plays a soft little *meow* when:
- claude finishes a response (`Stop` hook)
- claude needs your attention (`Notification` hook)

## setup

1. drop `meow.mp3` somewhere on your machine (e.g. `~/.claude/sounds/meow.mp3`)

2. add this to your `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "powershell.exe -File - <<< 'Add-Type -AssemblyName PresentationCore; $p = New-Object System.Windows.Media.MediaPlayer; $p.Open([System.Uri]::new(\"C:\\Users\\YOUR_USER\\.claude\\sounds\\meow.mp3\")); $p.Play(); Start-Sleep -Seconds 2'"
          }
        ]
      }
    ],
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "powershell.exe -File - <<< 'Add-Type -AssemblyName PresentationCore; $p = New-Object System.Windows.Media.MediaPlayer; $p.Open([System.Uri]::new(\"C:\\Users\\YOUR_USER\\.claude\\sounds\\meow.mp3\")); $p.Play(); Start-Sleep -Seconds 2'"
          }
        ]
      }
    ]
  }
}
```

3. replace `YOUR_USER` with your actual username

4. that's it. go be productive. your cat will let you know when it's time.

## on mac/linux

swap the command for something like:

```bash
# mac
afplay /path/to/meow.mp3

# linux
paplay /path/to/meow.mp3
```

## credits

meow sound from [Orange Free Sounds](https://orangefreesounds.com/) (CC0 license).

made with love (and claude) by anne.
