### Run OpenVPN server in Docker container
- create container with new volume /etc/openvpn and name openvpn-data  
  `docker run --name $OVPN_DATA -v /etc/openvpn busybox`  
- run a container with --volumes from openvpn-data container  
  `docker run -it --volumes-from $OVPN_DATA -v home/gmas/openvpn:/vpn.masgras.us --rm kylemanna/openvpn /bin/sh`  
- copy keys/server config for openvpn server to volume
- run container 
  `docker run --volumes-from $OVPN_DATA -d -p 1194:1194/udp --cap-add=NET_ADMIN kylemanna/openvpn`