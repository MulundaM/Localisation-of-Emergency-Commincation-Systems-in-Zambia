# Localisation-of-Emergency-Commincation-Systems-in-Zambia
This repository contains the configuration files and routing scripts used in the MEng dissertation titled:  "Design of a Localised Emergency System in Zambia"  Author: Mainde Mulunda   Programme: MEng Computer Communications   Institution: The University of Zambia
Transport and UE/PSAP Endpoints Registration (pjsip.conf)
; ---------- Transport Configuration ----------
[transport-udp]
type=transport
protocol=udp
bind=172.27.214.82:5060
allow_reload=yes

; ---------- Endpoints ----------

; ---------- UE 0955000000 ----------
[0955000000]
type=endpoint
context=default
transport=transport-udp
disallow=all
allow=ulaw
aors=0955000000
auth=auth0955000000
callerid="Dynamic" <0955000000>
direct_media=no
rewrite_contact=yes

[auth0955000000]
type=auth
auth_type=userpass
username=0955000000
password=1234

[0955000000]
type=aor
max_contacts=3

; ---------- UE 0955111111 ----------
[0955111111]
type=endpoint
context=default
transport=transport-udp
disallow=all
allow=ulaw
aors=0955111111
auth=auth0955111111
callerid="Dr-Koloko_Mansa" <0955111111>
direct_media=no
rewrite_contact=yes
[auth0955111111]
type=auth
auth_type=userpass
username=0955111111
password=1234

[0955111111]
type=aor
max_contacts=3


; ---------- UE 0955222222 ----------
[0955222222]
type=endpoint
context=default
transport=transport-udp
disallow=all
allow=ulaw
aors=0955222222
auth=auth0955222222
callerid="Chileshe_Choma" <0955222222>
direct_media=no
rewrite_contact=yes

[auth0955222222]
type=auth
auth_type=userpass
username=0955222222
password=1234

[0955222222]
type=aor
max_contacts=3

;==========================================================
;                      PSAPs
;==========================================================

; ---------- PSAP Mansa ----------
[0955777777]
type=endpoint
context=default
transport=transport-udp
disallow=all
allow=ulaw
aors=0955777777
auth=auth0955777777
callerid="PSAP-Mansa" <0955777777>
direct_media=no
rewrite_contact=yes

[auth0955777777]
type=auth
auth_type=userpass
username=0955777777
password=1234

[0955777777]
type=aor
max_contacts=3


; ---------- PSAP Choma ----------
[0955888888]
type=endpoint
context=default
transport=transport-udp
disallow=all
allow=ulaw
aors=0955888888
auth=auth0955888888
callerid="PSAP-Choma" <0955888888>
direct_media=no
rewrite_contact=yes

[auth0955888888]
type=auth
auth_type=userpass
username=0955888888
password=1234

[0955888888]
type=aor
max_contacts=3


; ---------- PSAP Lusaka ----------
[0955999999]
type=endpoint
context=default
transport=transport-udp
disallow=all
allow=ulaw
aors=0955999999
auth=auth0955999999
callerid="PSAP-Lusaka" <0955999999>
direct_media=no
rewrite_contact=yes

[auth0955999999]
type=auth
auth_type=userpass
username=0955999999
password=1234

[0955999999]
type=aor
max_contacts=3

Appendix B: CSV File (ue_lac_map.csv)
ue_number,lac,x,y
0955111111,1002,120,10
0955222222,1001,130,20
0955000000,1200,140,30

Appendix C: Dialplan (extensions.conf)

[default]
; Allow only specific UEs to make 991 calls
exten => 991,1,Answer()
 same => n,ExecIf($["${CALLERID(num)}" != "0955000000" & "${CALLERID(num)}" != "0955111111" & "${CALLERID(num)}" != "0955222222"]?Playback(privacy-incorrect))
 same => n,ExecIf($["${CALLERID(num)}" != "0955000000" & "${CALLERID(num)}" != "0955111111" & "${CALLERID(num)}" != "0955222222"]?Hangup())

 ; If allowed, invoke routing script
 same => n,NoOp(Emergency call received on 991 - invoking dynamic routing script)
 same => n,AGI(route991.py)
 same => n,NoOp(Routing to PSAP ${PSAP})
 same => n,Dial(PJSIP/${PSAP},60)
 same => n,Hangup()




Appendix D: Code for Centralised Routing (route991.py)
#!/usr/bin/env python3

import sys
import csv

def agi_write(msg):
    sys.stdout.write(msg + "\n")
    sys.stdout.flush()

def main():

    # --- Read AGI environment ---
    agi_env = {}
    for line in sys.stdin:
        line = line.strip()
        if line == "":
            break
        key, value = line.split(":", 1)
        agi_env[key.strip()] = value.strip()

    caller = agi_env.get("agi_callerid", "unknown")

    # Normalize caller ID
    caller = caller.replace("<", "").replace(">", "")
    caller = caller.split("@")[0].split(" ")[0]

    csv_path = "/var/lib/asterisk/ue_lac_map.csv"
    lac = "UNKNOWN"

    # --- Read LAC from CSV ---
    try:
        with open(csv_path, "r") as f:
            reader = csv.DictReader(f)
            for row in reader:
                if row["ue_number"] == caller:
                    lac = row["lac"]
                    break
    except Exception as e:
        agi_write(f'VERBOSE "CSV read error: {e}" 1')

    # --- CENTRALIZED ROUTING ---
    target = "0955999999"   # Lusaka PSAP

    # --- Debug output ---
    agi_write(f'VERBOSE "route991.py: DEBUG: Caller={caller}, LAC={lac}, Target={target}" 1')

    # --- Return routing decision to Asterisk ---
    agi_write(f'SET VARIABLE PSAP {target}')

if __name__ == "__main__":
    main()
Appendix E: Code for Localised Routing (route991.py)
#!/usr/bin/env python3
import sys
import csv

def agi_write(msg):
    sys.stdout.write(msg + "\n")
    sys.stdout.flush()  

def main():

    # --- Read AGI environment ---
    agi_env = {}
    for line in sys.stdin:
        line = line.strip()
        if line == "":
            break
        key, value = line.split(":", 1)
        agi_env[key.strip()] = value.strip()

    caller = agi_env.get("agi_callerid", "unknown")

    # Normalize caller ID
    caller = caller.replace("<", "").replace(">", "")
    caller = caller.split("@")[0].split(" ")[0]

    csv_path = "/var/lib/asterisk/ue_lac_map.csv"
    lac = "UNKNOWN"

    # --- Read LAC from CSV ---
    try:
        with open(csv_path, "r") as f:
            reader = csv.DictReader(f)
            for row in reader:
                if row["ue_number"] == caller:
                    lac = row["lac"]
                    break
    except Exception as e:
        agi_write(f'VERBOSE "CSV read error: {e}" 1')

    # --- LOCALISED ROUTING LOGIC ---
    if lac == "1001":
        target = "0955888888"  # Choma PSAP
    elif lac == "1002":
        target = "0955777777"  # Mansa PSAP
    else:
        target = "0955999999"  # Lusaka PSAP

    # --- Debug output ---
    agi_write(f'VERBOSE "route991.py: DEBUG: Caller={caller}, LAC={lac}, Target={target}" 1')

    # --- Return routing decision to Asterisk ---
    agi_write(f'SET VARIABLE PSAP {target}')

if __name__ == "__main__":
    main()

