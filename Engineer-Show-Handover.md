# Duty and Show Handover Procedure for MSPWaves Operations Staff

**Process Owner:** *r0nd0n*<br>
**Process Sponsor:** *globocop*

**Related Documents**
[Show Handover Instructions DJ
](https://github.com/MSP-Waves/MSP-Waves.github.io/wiki/DJ---Start-End-Broadcast)

## 1 Operational Security
OPSEC: Logon Details are given personally to each authorized and trained person individually. No logon details or server addresses must be divilged to anyone without prior authorization my the CTO or COO.

## 2 Expectations
### Engineer
- All text communication for this process must takes place in the [MSP Waves Operations Discord server](https://discord.gg/GvAftSv).
- If Discord is not operational, MSP-Waves Operations takes place on the *Telegram.org* platform.  Follow this [Invite Link](https://t.me/joinchat/EVPVAg2hKOTcJ2CcrU_UOQ)
- The MPS-Waves engineer on hand-over duty is designated by the *Show Handover Duty* role.
- A MSP-Waves engineer on hand-over duty who cannot fulfill duty must ensure cover. If no response via Discord, please call another engineer via Telegram.

### DJ
- Each DJ to make themselves known by tagging **`@Show Handover Duty`**  ***30 mins before their show*** in the <a href="https://discord.gg/te2nQT4">**MSPWaves OPS room for handover coordination**</a> 

## 3 Duties
### 1. MOBS (Master Open Broadcaster Software) Maintenance
Until further notice, the MOBS must be restarted at least every 8 hours to avoid hanging during a show. 
We have more than one MOBS server for contingency purposes. Server 1 is assumed until otherwise advised in the MOBS Status channel on Discord.
 
#### Procedure
1. Log into the MOBS via VNC
2. Stop the stream
3. Close OBS
4. Wait 5 seconds
5. Open OBS
6. Start stream
7. Verify that Discord Radio Botty is broadcasting. Please see also [Section 4 - Discord Stream Bot](https://github.com/MSP-Waves/globocop.github.io/wiki/Engineer-Show-Handover/_edit#4-discord-stream-bot-instructions)

### Show Handover for Engineers
Any trained MSP-Waves engineer is expected to be available at agreed times and handle show handover duties and technical support during this time.
#### Procedure
1. Coordinate with upcoming DJ in #show-handover channel to determine handover signal.
- Handover Signals (Choose for both start *and* end of show):
    - **Preferred**: DJ and OPS agree on exact hh:mm:ss UTC to begin the show via https://time.is/UTC
    - On-Air DJ signals "Now LIVE: [Upcoming DJ]" in #mspwaves-audience at the moment of signing off on-air. 
2. VNC into Master OBS Server(MOBS)10-15 mins before handoff

3. Check LIVE time on the bottom-right of OBS to ensure 9 hr mark doesn't occur during upcoming show (Restart OBS if it does)

4. Tell upcoming DJ to Start Streaming to MSP Waves OBS profile at least **5 mins *before*** start time, 15 mins before if audio needs checked.

5. On MOBS: Select the upcoming show name from the scene list in OBS (ordered chronologically per schedule)

6. Confirm with DJ they have started stream
    - 6.1 If the OBS Preview (left screen)remains black for 20 secs after confirmation, refresh VLC feed by selecting the "[dj] stream" Source, clicking the gear below, and first selecting "Stop when not visible, restart when visible", then "Always play even when not visible" 
    - 6.2. If Preview is still black after another 20 secs, open VLC>Tools>Preferences>Video tab>Output dropdown menu, and select either "XVideo output (XCB)" or "X11 video output(XCB)" (whichever one isn't selected upon opening). Hit save and cycle the [dj] stream Source again.
    - 6.3 If Preview is still black, ssh into our nginx VPS, run htop (sort by cpu), and confirm the ffmpeg stream is receiving the secret key i.e "ffmpeg -i rtmp://localhost/live/jfI3INe2vnP -threads..."

7. Once DJ feed appears in OBS Preview (resize to fit to screen if necessary), remind Upcoming DJ know in DM to watch for "Off to you [Upcoming DJ]" in the #mspwaves-audience channel as cue to start show

8. Count 5 secs after seeing "Off to you [Upcoming DJ]" cue, and hit the Transition button to the right of Preview (Upcoming DJ is now On-Air DJ)
    - However, it is preferable if you agree on the exact time to start brodcast and go-live. This should eliminate any GAP/dead air.

9. Adjust [dj] stream volume in Mixer if necessary, mute other volume sources

10. Open Discord, and, using the On-Air-DJ account, change assign the On-Air DJ server role to Active DJ by right-clicking the DJ's name and selecting it from the roles listed. Remove the role for the DJ going off-air if applicable and assign upcoming DJ or Backfill to the role.

11. Close VNC connection until next handoff

👍  **Contingency**
If for some reason the above steps cannot be accomplished:
-Direct Upcoming DJ to set OBS Profile to "Backup"
-Perform "Stop Streaming"----GO signal-----"Start Streaming" between DJs

## 4 Discord Stream Bot Instructions

If the @mspwaves bot ever quits playing the stream in the MSP Waves Listening channel, do these following steps:
<sub>***Note: all commands starting with `mspw!` must be made in the #mspwaves-audience channel***</sub>
1. First use `mspw!np` to see if it is playing **live**, if not use `mspw!stream rtmp://stream.mspwaves.com/live/live`
2. If no response try `mspw!restart` and repeat step 1.
3. If the bot doesn't rejoin the voice channel, or doesn't respond after restarting from discord, use `ssh  tech@stream.mspwaves.com` in PuTTy or a terminal window (password can be found in #show-handover-resources on the Ops discord server) <sub><b><i>NOTE: Don't share credentials with anyone!</b></i></sub>
4. Use the command `tmux a -t mspwaves` to bring up a nested terminal console
5. If the bot is running, use ***ctrl+c*** to stop the running process
6. Ensure you're in the `~/djbot/MusicBot` directory; if not, use `cd ~/djbot/MusicBot` to get into it
7. Run the `sudo ./runbot_linux.sh` command to start the bot
    - If bot doesn't automatically join the MSP Waves Listening channel, use `mspw!summon` in Discord
    - If bot doesn't automatically start playing the stream, use:
 `mspw!stream rtmp://localhost/live/live` in Discord to start it. 
5. To exit, focus on the terminal window, then press keys ***ctrl+b*** and then the letter ***d*** to detach 
6. Use ***ctrl+d*** or the X on the corner of the window to exit the ssh connection
___
## Staff Trained and Operational
Staff with vnc access and trained are
> r0nd0n YES <br>
> globocop YES <br>
> ma1neevent Trained but not avail, except in emergency<br>
> MenO YES<br>

###### tags: `mspwaves` `ops` `operations` `mspops` `handover`

## Definitions
**MOBS:** Master Open Broadcaster Software<br>
**SHD:** Show Handover Duty