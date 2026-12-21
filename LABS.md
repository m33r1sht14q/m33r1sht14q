[← Back to my GitHub profile](https://github.com/m33r1sht14q) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/meer-ishtiaq-375574284/)

# Security lab portfolio

I’m Muhammad Meer Ishtiaq. These three lab notes cover the checks I used to diagnose a missing endpoint, verify a network block and preserve a disk image.

## A silent Windows agent

**Why was a Windows endpoint missing from the Wazuh dashboard?**

I connected Windows 11 and Ubuntu endpoints to a central Wazuh manager. The Windows agent had the wrong manager address. I corrected it and confirmed that the agent connected.

![Windows and Ubuntu agents send logs to the Wazuh manager, which presents alerts in the dashboard. A separate network view lets me check the traffic in transit.](./telemetry.svg)

I checked the network traffic separately to verify that the logs were encrypted in transit. The traffic view and the dashboard answered different questions.

| Check | Evidence |
| --- | --- |
| Can the agent reach the manager? | The agent connected after I fixed the address. |
| Are the logs protected in transit? | I inspected the traffic between the endpoint and the manager. |
| Did a software update resolve a finding? | After I updated Node.js, I verified that Wazuh cleared the finding. |

[View my Ansible SOC automation repository](https://github.com/m33r1sht14q/ansible-soc-automation)

## An alert or a block?

**Did the Ubuntu gateway actually stop the matching traffic?**

A Suricata alert showed me that a rule had matched. I still needed to check what happened to the traffic.

1. I moved Suricata from passive detection to inline prevention on an Ubuntu gateway.
2. I ran a simulation and confirmed the gateway blocked the traffic that matched the rule.
3. I compared CPU usage and network throughput in Checkmk against the gateway’s baseline.

I treated the block and the performance readings as separate results. The first showed whether prevention worked. The second showed how the gateway handled the workload.

## A disk image across two systems

**Was the copy I opened on Kali Linux the same image I acquired on Windows?**

| Stage | What I checked |
| --- | --- |
| Acquisition | I imaged the drive on Windows 11 and recorded the image’s MD5 checksum. |
| Transfer | I compared the checksum of the transferred copy on Kali Linux with the original value. |
| Examination | I converted the image to E01 with <code>ewfacquire</code> and used <code>xmount</code> for read-only NTFS analysis. |

I compared the copies before converting formats. The E01 container has a different file structure, so its file checksum answers a different question.

In a separate recovery exercise, I recovered two deleted NTFS files to another drive and examined file metadata with FTK Imager.

---

[Back to my profile](https://github.com/m33r1sht14q) &nbsp; · &nbsp; [Connect on LinkedIn](https://www.linkedin.com/in/meer-ishtiaq-375574284/)
