1. tmate (inbound shell INTO this box)

tmate gives you an SSH session into this box tunneled out through tmate's servers — no port forwarding or public IP needed, which is exactly right since this box is behind NAT.

Install and prep: 
sudo apt install -y tmate
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519   # only if you have no SSH key yet; tmate requires one

Start a session:
tmate 
It opens a tmux-like shell and prints connection strings at the bottom. To see them again from inside the session:
tmate show-messages

You'll get lines like:
ssh <token>@nyc1.tmate.io          # read-write access
ssh ro-<token>@nyc1.tmate.io       # read-only access
web session: https://tmate.io/t/<token>

From any other machine, run that ssh command and you're in this box, attached to the same terminal.

Headless/persistent variant (start it detached, e.g. before doing risky VPN changes):
tmate -S /tmp/tmate.sock new-session -d                      # start detached
tmate -S /tmp/tmate.sock wait tmate-ready                    # wait until connected
tmate -S /tmp/tmate.sock display -p '#{tmate_ssh}'           # print the ssh command to use remotely

The session lives until the tmate process exits (exit inside it, or tmate -S /tmp/tmate.sock kill-server).

Security notes: anyone with the read-write token gets a full shell as your user, and the session is relayed through tmate.io's infrastructure — treat the token like a password and don't
paste it anywhere public. For long-term access you'd eventually want a self-hosted tmate-ssh-server or a proper VPN/reverse tunnel instead.

Recommended order given your goal: start the detached tmate session first, confirm you can SSH in from outside via the tmate address, and only then bring up the OpenVPN client — that way
if the VPN steals your default route and kills your normal SSH path, you still have a way back in.

2. OpenVPN client (outbound VPN from this box)

Install: 
sudo apt update && sudo apt install -y openvpn

Connect — you need a client profile (.ovpn file) from whoever runs the VPN server (your provider's dashboard, your company IT, or exported from your own server). Once you have it:

# Foreground (Ctrl+C to disconnect) — good for first test
sudo openvpn --config ~/client.ovpn

# If the server requires username/password, add: --auth-user-pass

Run it as a managed service instead (survives logout, starts on boot):
sudo cp ~/1744226909840.ovpn /etc/openvpn/client/myvpn.conf   # note: must end in .conf
sudo systemctl enable --now openvpn-client@myvpn       
systemctl status openvpn-client@myvpn                  # check it came up

Verify the tunnel:
ip -br a          # look for a tun0 interface with an IP
curl ifconfig.me  # should show the VPN exit IP if the VPN routes all traffic

Two caveats for this particular box:
- This is a VM on a NAT network (10.0.2.2) with Docker bridges configured. If your VPN pushes routes that overlap 172.17–172.19.x.x or 192.168.122.x, Docker/libvirt networking may
conflict — pick a VPN subnet that doesn't collide, or add pull-filter ignore "route 172." type lines to the .ovpn.
- If the VPN routes all traffic (redirect-gateway), your existing SSH session to this box may drop unless the VPN config keeps the local gateway route. That's another reason tmate (below)
is a good escape hatch.

If you don't have a .ovpn file and actually want to build your own OpenVPN server somewhere to connect to, tell me and I'll walk through that separately (it's a much bigger setup — PKI,
certs, etc.).

3. Type Ctrt+c or q to exit the dialog

4. Create a safety nested tmux session
TMUX='' tmux

To escape back to the tmate session, press Ctrl+b, then Ctrl+b,d. Otherwise back to the original box, just Ctrl+b,d.

5. To reattach,
TMUX='' tmux ls
TMUX='' tmux attach -t <terminal e.g. 0>