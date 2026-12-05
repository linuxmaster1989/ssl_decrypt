Proof-of-concept client/server scripts for capturing TLS 1.3 web traffic with `tcpdump`, logging ephemeral session secrets via Python `ssl` (`keylog_filename` / `SSLKEYLOGFILE`), and decrypting with `tshark`.

run.py Server-side CLI (dependency check/install, interface & IP selection, `tcpdump` capture, key paste, `tshark` decryption).
termux_client.py Client-side script for Termux to trigger requests and print session secrets.

# ==========================================
# TLS 1.3 KEYLOG CAPTURE & DECRYPT CHEATSHEET
# ==========================================

# --- 1. TERMUX (CLIENT) ---
# Run keylog client & print clean keys (no # comments or blank lines)
python3 ~/tls_poc_pkg/termux_client.py
grep -v '^#' ~/ssl.key | grep -v '^$'

# --- 2. UBUNTU VPS (CAPTURE & KEY APPEND) ---
# Run interactive server script
sudo python3 ~/tls_poc_pkg/run.py

# Or start tcpdump manually on enp1s0 (adjust IP / pcap path as needed)
tcpdump -i enp1s0 -s 0 -w /root/captures/session.pcap 'host 144.172.85.236 and port 443'

# Append pasted keys cleanly to ssl.key
cat << 'EOF' >> /root/captures/ssl.key
EOF

# --- 3. UBUNTU VPS (DECRYPT & INSPECT) ---
# List unique decrypted streams & HTTP/HTTP2 frames
tshark -r /root/captures/session.pcap \
  -o tls.keylog_file:/root/captures/ssl.key \
  -Y "http or http2" \
  -T fields -e tcp.stream -e frame.number -e ip.src -e ip.dst -e http.request.method -e http.response.code | sort -u

# Inspect headers on a stream (replace STREAM_ID, e.g. 3 or 40)
tshark -r /root/captures/session.pcap \
  -o tls.keylog_file:/root/captures/ssl.key \
  -Y "tcp.stream eq STREAM_ID and http" \
  -T fields -e frame.number -e http.request.line -e http.response.line

# Check payload bytes (http.file_data)
tshark -r /root/captures/session.pcap \
  -o tls.keylog_file:/root/captures/ssl.key \
  -Y "tcp.stream eq STREAM_ID and http.file_data" \
  -T fields -e frame.number -e http.file_data

# Follow full ASCII stream
tshark -r /root/captures/session.pcap \
  -o tls.keylog_file:/root/captures/ssl.key \
  -q -z follow,tcp,ascii,STREAM_ID

# --- 4. CLEANUP / STOP PROCESSES ---
pkill -INT -f tcpdump; pkill -TERM -f tshark; sleep 1; pkill -9 -f tcpdump; pkill -9 -f tshark; pgrep -af "tcpdump|tshark" || echo "All tcpdump and tshark processes stopped."
free -h

