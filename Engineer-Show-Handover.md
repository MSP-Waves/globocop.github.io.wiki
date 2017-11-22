# Duty and Show Handover Procedure for MSPWaves Operations Staff

## Process Owner
:::success
Process Owner
> [name=r0nd0n] 

Process Sponsor
> > [name=globocop] 
:::

## Operational Security
:::warning
OPSEC: Logon Details are given personally to each authorized and trained person individually.
:::


## Assumptions
:::info
- All text communication for this process takes place in the MSP Waves Operations Discord server.
 
- The Handover OPS person on duty, designated by the *Show Handover Duty* role, is available on time discussed with other SHD role members. 

- There can be more than one OPS staff on duty. However, only one single ops should handle the show handover coordination with the DJ and only one person should VNC into the MOBS server.

- Is named in the MSP Waves OPS #obs-master-status room.

- Each DJ to make themselves known by tagging **`@Show Handover Duty`**  ***30 mins before their show*** in the <a href="https://discord.gg/te2nQT4">**MSPWaves OPS room for handover coordination**</a> 

- Until further notice, the MOBS must be restarted at least every 8 hours to avoid hanging during a show. <sub>*Currently under RCA*</sub>
:::
___
### Standard Message to all DJs Sent: 
:::info
> > NOTE TO DJs: Dear MSP Waves DJs: Going forward, please make yourself known 30 mins before the show in the MSPWaves OPS room for handover coordination (https://discord.gg/te2nQT4) by tagging the **`@Show Handover Duty`** role.
> > 
> > Thank you!
:::
___
## Procedure
:::success
1. Make your availability known with tag **@Show Handover Duty** in #mobs-status channel i.e. "I have next handoff @SHD"
2. Coordinate with upcoming DJ in #show-handover channel to determine handover signal.
- Handover Signals (Choose for both start *and* end of show):
    - **Preferred**: DJ and OPS agree on exact hh:mm:ss UTC to begin the show via https://time.is/UTC
    - On-Air DJ signals "Now LIVE: [Upcoming DJ]" in #mspwaves-audience at the moment of signing off on-air. 
3. VNC into Master OBS Server(MOBS)10-15 mins before handoff

4. Check LIVE time on the bottom-right of OBS to ensure 9 hr mark doesn't occur during upcoming show (Restart OBS if it does)

5. Tell upcoming DJ to Start Streaming to MSP Waves OBS profile at least **5 mins *before*** start time, 15 mins before if audio needs checked.

6. On MOBS: Select the upcoming show name from the scene list in OBS (ordered chronologically per schedule)

7. Confirm with DJ they have started stream
    - 7.1 If the OBS Preview (left screen)remains black for 20 secs after confirmation, refresh VLC feed by selecting the "[dj] stream" Source, clicking the gear below, and first selecting "Stop when not visible, restart when visible", then "Always play even when not visible" 
    - 7.2. If Preview is still black after another 20 secs, open VLC>Tools>Preferences>Video tab>Output dropdown menu, and select either "XVideo output (XCB)" or "X11 video output(XCB)" (whichever one isn't selected upon opening). Hit save and cycle the [dj] stream Source again.
    - 7.3 If Preview is still black, ssh into root@stream.mspwaves.com, run htop (sort by cpu), and confirm the ffmpeg stream is receiving the secret key i.e "ffmpeg -i rtmp://localhost/live/jfI3INe2vnP -threads..."

8. Once DJ feed appears in OBS Preview (resize to fit to screen if necessary), remind Upcoming DJ know in DM to watch for "Off to you [Upcoming DJ]" in the #mspwaves-audience channel as cue to start show

9. Count 5 secs after seeing "Off to you [Upcoming DJ]" cue, and hit the Transition button to the right of Preview (Upcoming DJ is now On-Air DJ)
    - However, it is preferable if you agree on the exact time to start brodcast and go-live. This should eliminate any GAP/dead air.

10. Adjust [dj] stream volume in Mixer if necessary, mute other volume sources

11. Open Discord, and, using the On-Air-DJ account, change assign the On-Air DJ server role to Active DJ by right-clicking the DJ's name and selecting it from the roles listed. Remove the role for the DJ going off-air if applicable and assign upcoming DJ or Backfill to the role.

12. Close VNC connection until next handoff

:::danger
**Contingency**
If for some reason the above steps cannot be accomplished:
-Direct Upcoming DJ to set OBS Profile to "Backup"
-Perform "Stop Streaming"----GO signal-----"Start Streaming" between DJs
:::


## Discord Stream Bot Instructions
:::danger
If the @mspwaves bot ever quits playing the stream in the MSP Waves Listening channel, do these following steps:
<sub>***Note: all commands starting with `mspw!` must be made in the #mspwaves-audience channel***</sub>
1. First use `mspw!stream rtmp://localhost/live/live`, and if no response try `mspw!restart` to see if that fixes the problem
2. `ssh  root@stream.mspwaves.com` in PuTTy or a terminal window <sub><b><i>NOTE: Don't share credentials with anyone!</b></i></sub>
2. Use the command `tmux a -t mspwaves` to bring up a nested terminal console
3. Ensure you're in the `~/djbot/MusicBot` directory; if not, use `cd ~/djbot/MusicBot` to get into it
4. Run the `python3 run.py` command to start the bot
    - If bot doesn't automatically join the MSP Waves Listening channel, use `mspw!summon` in Discord
    - If bot doesn't automatically start playing the stream, use:
 `mspw!stream rtmp://localhost/live/live` in Discord to start it. 
5. To exit, focus on the terminal window, then press keys ***ctrl+b*** and then the letter ***d*** to detach 
6. Use ***ctrl+d*** or the X on the corner of the window to exit the ssh connection



::: 
___
## Staff Trained and Operational
:::warning
Staff with vnc access and trained are
> [name=r0nd0n] YES
> [name=globocop] YES
> [name=ma1neevent] IN PROGRESS
> [name=crimsonclad]

:::success
Related document: [MSP Waves Handover Procedure for DJs](https://hackmd.io/s/SkgzIDWj-)

:::
###### tags: `mspwaves` `ops` `operations` `mspops` handover`

*[MOBS]: Master Open Broadcaster Service
*[SHD]: Show Handover Duty