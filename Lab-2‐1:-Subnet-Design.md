<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Network Lab 2-1: School Network Design &amp; Build</h1>
<p> Charles Batista <br>
 January 25, 2026<br>
<strong>Network:</strong> 10.12.0.0/16</p>
<hr>
<p>A hierarchical school network with:</p>
<ul>
<li>4 Edge Switches (2960-24TT)</li>
<li>2 Core Switches (3560-24PS)</li>
<li>7 VLANs for different user groups</li>
<li>Inter-VLAN routing</li>
</ul>
<hr>
<h2>Part 1: Navigating Cisco IOS</h2>
<h3>How to Know What Mode You're In</h3>
<p>Look at the <strong>prompt</strong>:</p>
<pre><code>Switch&gt;           ← User mode (&gt;) - can't do much here
Switch#           ← Privileged mode (#) - can view configs
Switch(config)#   ← Global config (config)# - make changes here
Switch(config-if)# ← Interface config (config-if)# - configuring a port
</code></pre>
<h3>Basic Navigation Commands</h3>
<pre><code class="language-cisco">enable                  → Go from &gt; to #
configure terminal      → Go from # to (config)#
interface fa0/1         → Enter interface mode
exit                    → Go back one level
end                     → Jump straight back to #
</code></pre>
<p><strong>Pro tip:</strong> Just type <code>conf t</code> instead of <code>configure terminal</code>.</p>
<hr>
<h2>Part 2: Creating VLANs</h2>
<h3>The Commands</h3>
<pre><code class="language-cisco">Switch&gt; enable
Switch# configure terminal
Switch(config)# vlan 100
Switch(config-vlan)# name FacStaff
Switch(config-vlan)# exit
Switch(config)# vlan 110
Switch(config-vlan)# name Student
Switch(config-vlan)# exit
</code></pre>
<h3>Verify VLANs Were Created</h3>
<pre><code class="language-cisco">Switch# show vlan brief
</code></pre>
<hr>
<h2>Part 3: Access Ports vs Trunk Ports</h2>
<ul>
<li><strong>Access Port</strong> = connects to end devices (PCs, laptops) - carries ONE VLAN</li>
<li><strong>Trunk Port</strong> = connects to other switches - carries MULTIPLE VLANs</li>
</ul>
<h3>Setting Up Access Ports</h3>
<pre><code class="language-cisco">Switch(config)# interface FastEthernet 0/4
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 100
Switch(config-if)# exit
</code></pre>
<h3>Setting Up Trunk Ports</h3>
<p><strong>On 2960 Switches (Edge):</strong></p>
<pre><code class="language-cisco">Switch(config)# interface FastEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 100,110,130,140
Switch(config-if)# exit
</code></pre>
<p><strong>On 3560 Switches (Core):</strong></p>
<pre><code class="language-cisco">Switch(config)# interface FastEthernet 0/1
Switch(config-if)# switchport trunk encapsulation dot1q
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 100,110,130,140
Switch(config-if)# exit
</code></pre>
<h3>Verify Trunks</h3>
<pre><code class="language-cisco">Switch# show interfaces trunk
</code></pre>
<hr>
<h2>Part 4: Configuring Interface Ranges</h2>
<pre><code class="language-cisco">Switch(config)# interface range FastEthernet 0/4-12
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 100
Switch(config-if-range)# exit
</code></pre>
<p><strong>This configures ports 4 through 12 in ONE shot!</strong></p>
<h3>Example Configuration</h3>
<pre><code class="language-cisco">! Put ports 4-12 in VLAN 100 (FacStaff)
interface range FastEthernet 0/4-12
 switchport mode access
 switchport access vlan 100

! Put ports 13-20 in VLAN 110 (Student)  
interface range FastEthernet 0/13-20
 switchport mode access
 switchport access vlan 110

! Put ports 21-24 in VLAN 130 (Lab)
interface range FastEthernet 0/21-24
 switchport mode access
 switchport access vlan 130
</code></pre>
<hr>
<h2>What Went Wrong (Mistakes I Made)</h2>
<h3>Mistake #1: Wrong Cables</h3>
<p><strong>Problem:</strong> Used straight-through cables between switches<br>
<strong>Fix:</strong> Use <strong>crossover cables</strong> to connect switch-to-switch<br>
<strong>Lesson:</strong> Green triangles = good. Red triangles = wrong cable type!</p>
<h3>Mistake #2: Forgot "switchport mode access"</h3>
<p><strong>Problem:</strong> Ports wouldn't work even though VLAN was assigned<br>
<strong>Fix:</strong> Always set <code>switchport mode access</code> BEFORE assigning VLAN<br>
<strong>Lesson:</strong> Two commands are needed, not just one!</p>
<h3>Mistake #3: Native VLAN Mismatch</h3>
<p><strong>Problem:</strong> Got CDP warnings about native VLAN mismatch<br>
<strong>Fix:</strong> Made sure both ends of trunk use same native VLAN (VLAN 1)</p>
<pre><code class="language-cisco">switchport trunk native vlan 1
</code></pre>
<p><strong>Lesson:</strong> Both sides of a trunk must match!</p>
<h3>Mistake #4: Tried to Configure Routing on Edge Switches</h3>
<p><strong>Problem:</strong> Put IP addresses on VLAN interfaces on 2960 switches<br>
<strong>Fix:</strong> Only the CORE switches (3560) should have IP addresses on VLANs<br>
<strong>Lesson:</strong> Know your switch models! 2960 = Layer 2 only, 3560 = Layer 3</p>
<hr>
<h2>What Worked (Successes!)</h2>
<h3>Success #1: Interface Ranges</h3>
<p>Using <code>interface range</code> command. 20 ports configured in 3 commands instead of 60 commands!</p>
<h3>Success #2: Organized IP Scheme</h3>
<p>Kept my IPs organized:</p>
<ul>
<li>East side: .10, .11, .12, .13</li>
<li>West side: .20, .21, .22, .23</li>
</ul>
<p>Made troubleshooting way easier!</p>
<h3>Success #3: Verification Commands</h3>
<p>Learned to verify each step:</p>
<pre><code class="language-cisco">show vlan brief          → Check VLANs
show interfaces trunk    → Check trunks  
show mac address-table   → Check what devices are learned
show ip route            → Check routing (on core switch)
</code></pre>
<h3>Success #4: Systematic Approach</h3>
<p>Did it in order:</p>
<ol>
<li>Configure VLANs first</li>
<li>Then access ports</li>
<li>Then trunk ports</li>
<li>Then connect cables</li>
<li>Finally enable routing</li>
</ol>
<p>No skipping steps = fewer problems!</p>
<hr>
<h2>Key Commands Cheat Sheet</h2>
<pre><code class="language-cisco"># Navigation
enable                              → User to Privileged
configure terminal                  → Privileged to Config
exit                                → Go back one level

# VLANs
vlan 100                            → Create VLAN 100
name FacStaff                       → Name the VLAN
show vlan brief                     → See all VLANs

# Access Ports
interface FastEthernet 0/4          → Enter interface
switchport mode access              → Make it an access port
switchport access vlan 100          → Put in VLAN 100

# Trunk Ports
interface FastEthernet 0/1
switchport mode trunk               → Make it a trunk
switchport trunk allowed vlan 100,110,130,140  → Allow VLANs

# Interface Ranges
interface range FastEthernet 0/4-12 → Configure multiple ports
switchport mode access              → Apply to all ports in range
switchport access vlan 100          → Apply to all ports in range

# Verification
show vlan brief                     → Check VLANs
show interfaces trunk               → Check trunks
show interfaces status              → Check port status
show mac address-table              → Check learned MACs
show running-config                 → See entire config

# Save Your Work!
write memory                        → Save config
(or copy running-config startup-config)
</code></pre>
<hr>
<h2>Final Thoughts</h2>
<p>This lab taught me:</p>
<ol>
<li><strong>Take your time</strong> - rushing causes mistakes</li>
<li><strong>Verify each step</strong> - don't assume it worked</li>
<li><strong>Physical layer matters</strong> - check your cables!</li>
<li><strong>Cisco IOS isn't scary</strong> - the prompts tell you exactly where you are</li>
<li><strong>Interface ranges are amazing</strong> - use them!</li>
</ol>
<p><strong>Time spent:</strong></p>
<ul>
<li>First attempt: 3+ hours (lots of troubleshooting)</li>
<li>Second attempt: 45 minutes (knew what I was doing)</li>
</ul>
<hr>
<h2>My Network Design</h2>

VLAN | Name | Network | Mask | Gateway
-- | -- | -- | -- | --
1 | Management | 10.12.1.0 | /24 | 10.12.1.1
100 | FacStaff | 10.12.100.0 | /24 | 10.12.100.1
110 | Student | 10.12.110.0 | /24 | 10.12.110.1
130 | StuLab1 | 10.12.130.0 | /24 | 10.12.130.1
140 | StuLab2 | 10.12.140.0 | /24 | 10.12.140.1
200 | StuWireless | 10.12.200.0 | /23 | 10.12.200.1
210 | FSWireless | 10.12.210.0 | /24 | 10.12.210.1


<hr>
<p><strong>Status:</strong> Lab Complete - All devices can ping each other!</p></body></html><!--EndFragment-->
</body>
</html>