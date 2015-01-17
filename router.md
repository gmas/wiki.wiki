* WIFI:
  * A PCIe nl80211 compatible wireless device (e.g. ath9k):
  * List of compat cards [http://wiki.ipfire.org/en/hardware/networking](http://wiki.ipfire.org/en/hardware/networking)
  * TP-Link TL-WN881ND (rev 01)	 168c:002e, ath9k, 300 Mbps Wireless N PCI-E Adapter, in lspci identified as Atheros AR9287. Used as Access Point. hostapd HT Caps string used : [HT20][HT40+][HT40-][SHORT-GI-40][TX-STBC][RX-STBC1][DSSS_CCK-40]. LOW PROFILE ADAPTER INCLUDED
  * X1: http://www.newegg.com/Product/Product.aspx?Item=N82E16833704059

* Performance
  * http://www.homenetworkenabled.com/content.php?177-Your-gigabit-network-what-kind-of-speed-should-you-really-expect
  * http://www.smallnetbuilder.com/nas/nas-howto/31677-build-a-compact-low-power-atom-server

* Linux:
  * Use ansible to configure 
  * Use linux-lts kernel package
  * gateway setup: https://wiki.archlinux.org/index.php/Router
  * bind eth0(LAN) and wlan1 as br0
  * Firewall: [Shorewall](https://wiki.archlinux.org/index.php/Shorewall)
  * IPv6 router with DHCP
  * traffic shaper: https://wiki.archlinux.org/index.php/Router#Traffic_shaping
    * prioritize Skype 
    * high priority for IM (gtalk, ym), Spotify, netflix
    * HTTP guarantee 20% BW
    * torrents up to 90% when available
  * PeerGuardian for DL/nas box: https://wiki.archlinux.org/index.php/PeerGuardian_Linux
  * ICMP rate limiting. 
  * snort honeypot

* Kernel/modules config:  
  * HDMI Video config:  
    1. configure Grub with kernel command line option  
      ```bash
      #/etc/default/grub:
      GRUB_CMDLINE_LINUX="video=LVDS-1:d"
      ```

    1. regenerate grub config  
       ```bash
       grub-mkconfig -o /boot/grub/grub.cfg
       ```

  * Autoload ethernet modules  
    ```bash
    #/etc/modules-load.d/tg3.conf:
    broadcom
    tg3
    ```

  * Configure Ethernet: 
    ```bash
    cp /etc/netctl/examples/ethernet-dhcp /etc/netctl/_profile_
    netctl start _profile_
    netctl enable _profile_
    ```  

* Ansible
  * install python2 and symlink:
  ```bash
  sudo pacman -S python2
  sudo ln -s /usr/bin/python2 /usr/bin/python
  ```
  OR
  * run Ansible bootstrap playbook:
  ```
  ---
  - name: Update pacman database, Upgrade packages
    raw: /usr/bin/pacman -Sy --noconfirm --quiet
 
  - name: Install Python2
    raw: /usr/bin/pacman -S python2 --noconfirm --quiet
 
  - name: Install Python PIP
    raw: /usr/bin/pacman -S python2-pip --noconfirm --quiet
 
  - name: Symlink python2 to python on Arch Linux
    raw: "{{item}}"
    with_items:
      - ln -nsf /usr/bin/python2 /usr/bin/python
      - ln -nsf /usr/bin/python2-config /usr/bin/python-config
      - ln -nsf /usr/bin/pip2 /usr/bin/pip
  ```

  * Run Ansible playbooks:
  ```bash
  ansible-playbook -i router -K -u gmas router.yml
  ```
