Proof-of-concept client/server scripts for capturing TLS 1.3 web traffic with `tcpdump`, logging ephemeral session secrets via Python `ssl` (`keylog_filename` / `SSLKEYLOGFILE`), and decrypting with `tshark`.

run.py Server-side CLI (dependency check/install, interface & IP selection, `tcpdump` capture, key paste, `tshark` decryption).
termux_client.py Client-side script for Termux to trigger requests and print session secrets.
