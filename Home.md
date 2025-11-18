ssss

unlock lockdown system:
1. Set to MFG mode J25 (2-3)
2. Restart BMC
3. ipmitool -I lanplus -U <bmc-userid> -P <bmc-password> -H <bmc-ip> raw 0x3a 0xf2 0x10 0xd8 0x80
4. Restart BMC
5. Recover back to Normal mode J25 (2-3)

Local → Portal activation:
( promote to Premium mode )
1. Set MFG mode J25 (2-3)
2. Restart BMC
3. ipmitool -I lanplus -U <bmc-userid> -P <bmc-password> -H <bmc-ip> raw 0x3a 0xf2 0x10 0xea 0x1
4. Restart BMC
5. Recover back to Normal mode J25 (2-3)

Portal → Local activation :
( Downgrade to Standard mode )
1. Set MFG mode J25 (2-3)
2. Restart BMC
3. ipmitool -I lanplus -U <bmc-userid> -P <bmc-password> -H <bmc-ip> raw 0x3a 0xf2 0x10 0xea 0x0
4. Restart BMC
5. Recover back to Normal mode J25 (2-3)
