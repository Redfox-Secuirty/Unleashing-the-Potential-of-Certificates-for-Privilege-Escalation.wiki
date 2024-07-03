Maintaining proactive defences against emerging cyber threats is of the utmost importance in today's rapidly changing cybersecurity environment, and one area that has gained more consideration recently is privilege escalation: the practice of gaining higher-level access within systems or networks has received much thought and consideration. One technique known as CertPotato uses certificates to escalate privileges and gain control over machines. We will explore its inner workings, the role of certificate templates, and how a CertPotato attack chain can elevate privileges up to NT AUTHORITY SYSTEM. Secure your seat belts for an exciting journey into privilege escalation using certificates!

# **Understanding ADCS: A Key to Privilege Escalation**

**Exploring Public Key Infrastructure**

Before diving into privilege escalation, let's first become acquainted with Public Key Infrastructure (PKI). PKI is an infrastructure used for creating, managing, and revoking certificates and public/private keys—one such implementation in Windows is Active Directory Certificate Services (ADCS). Introduced in Windows Server 2000, ADCS seamlessly integrates with various Microsoft services, including TLS certificates, binary signing, user authentication, and file system encryption.

**Unveiling the Power of Certificate Templates**

To streamline the certificate creation process in Active Directory, certificate templates come into play. These templates allow us to specify various parameters and rights associated with the certificates issued from them. ADCS allows us to specify various parameters about our certificates, such as their validity period, who has access to enroll, and the Extended Key Usage (EKU), which determines its use. It offers several predefined templates - Machine being one - which can be requested by any machine account that belongs to the Domain Computers domain group.

**Setting the Stage: Our Test Environment**

To illustrate the CertPotato attack chain, let's set the stage with a test environment. We have three machines in our setup:

> * **DC (10.0.2.10):** The domain controller where the certificate authority is located.

> * **CA (10.0.2.100):** An application server with the IIS service installed.

> * **Kali Linux (10.0.2.15):** Our trusty hacking machine.

Now, imagine we have successfully uploaded a web shell onto the IIS server. By running the whoami command, we can see that the service account used is iis apppool\test, a Microsoft virtual account. 

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/956b5c9f-8e1b-468e-94cc-28f0972513d5)

But what exactly is a service account?

**Understanding Service Accounts**

> * Microsoft defines a service account as an explicit user account designed to provide security context for services running on Windows Server operating systems.

> * Each Windows machine comes equipped with several predefined service accounts, such as LocalSystem (NT AUTHORITY SYSTEM), NetworkService (NT AUTHORITYNetwork Service), and LocalService (NT AUTHORITYLocal Service).

> * These accounts have different privileges on the machine. Only the LocalSystem and NetworkService accounts use the computer account to authenticate with other machines on the internal network.

> * In addition to the built-in service accounts, Windows Server 2008 R2 introduced standalone managed service accounts (sMSA), group-managed service accounts (gMSA), and virtual accounts. 

> * These accounts facilitate service management, with password complexity and renewal managed by Active Directory. 

> * Virtual accounts, in particular, are local managed service accounts used by services like IIS, Exchange, and MSSQL.

### **Exploiting the Situation: CertPotato Attack Chain**

With our web shell running as the “iis apppool\test” account, we can leverage the CertPotato attack chain to escalate our privileges and gain control over the machine. While the popular technique of [Delegate 2 Thyself](https://exploit.ph/delegate-2-thyself.html) by Charlie Clark uses RBCD to elevate privileges, CertPotato presents an alternative approach using ADCS. Let's explore each step of the CertPotato attack chain.

### **Enumerating Remote Shares**

To kickstart the attack chain, let's enumerate a remote share from our web shell. Surprisingly, we discover that the default pool account does not attempt to authenticate but the CA$ machine account. This means that when requesting remote information, the operating system falls back to the machine account (CA$) to perform the authentication, which is a valid account within the Active Directory.

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/6a7ecafb-330a-4c3a-832c-34a8074c6b19)

`responder –I eth0`

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/959dc8fd-8b6b-4f16-b2a6-c919fd987480)

From the above response, we can see that the authentication to our responder server is not coming as service account, it is coming as CA$ machine account.
Coming to the scenario, we can abuse service account using tgtdeleg trick to obtain a useful TGT to request a certificate as the machine account.

Before that we have to understand what TGT delegation is. So, Accounts with Service Principal Name (SPN) records, whether machine or otherwise, that have been granted unconstrained delegation rights can impersonate users to authenticate to any service on any host. This is possible because when a user with these rights attempts to access a service or server, the AP_REQ packet sent contains an Authenticator encrypted with the session key received in the first Ticket Granting Service Response (TGS-REP) along with the Service Ticket. Among the elements within this authenticator is a delegation Ticket Granting Ticket (TGT) with the key linked to the user seeking access with unconstrained delegation.
Therefore, if one manages to obtain the AP_REQ packet and the key used for encrypting the authenticator, they can retrieve the delegation TGT of the user and its associated session key, enabling them to perform unauthorized actions under the guise of that user.

Uploaded Rubeus.exe to target system, and obtain delegation TGT.

`.\Rubeus.exe tgtdeleg /nowrap`

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/bc24e7e1-6cfc-43a5-b682-01247065ce4b)

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/821de1e7-4916-4d92-8825-f9bb386bc894)

After obtaining the TGT decoded it using base64 and save it to a new file ticket.kirbi.

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/0ca4a15d-9f72-4e80-bc26-00830f2fec77)

Using Impacket’s ticketConverter converted kirbi file into ccache file format and exported it into memory to establish session as CA$ machine account without credentials. 

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/f35dc1bf-79e4-4441-97ae-0aee516ade52)

## **Retrieving Certificate Authority Information**

Expanding our survey, we can also retrieve Certificate Authority (CA) information. This allows us to gather insights into the CA's configuration, including the templates it supports and the certificates it has issued.

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/ee5d7c53-bb74-4308-a387-c4e59e27afb1)

### **Requesting a Machine Certificate**

Now, let's use [Certipy](https://github.com/ly4k/Certipy) tool, to request a certificate using our machine account's Ticket-Granting Ticket (TGT). With the TGT loaded, we can enumerate the available certificate templates and choose the "Machine" template. Alternatively, any certificate template with the EKU "Client Authentication" that our machine account can enroll in would suffice

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/bca2d2ff-4423-47a9-92b7-b17a5c786005)

Using certipy for requesting CA$ machine certificate.

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/86314e41-be13-49e2-bc5e-5c848da742c4)

Now, using the CA$ certificate, we can use PKINIT authentication technique to obtain the CA$ account hash.
To escalate our privileges further, we can exploit PKINIT authentication, a feature of Kerberos that supports asymmetric authentication. PKINIT allows us to sign the timestamp during pre-authentication with the private key associated with a valid certificate instead of using a password derivative. However, PKINIT authentication requires the obtained certificate to have specific Extended Key Usages (EKUs), such as "Client Authentication" or "PKINIT Client Authentication. Read more about PKINIT [here](https://posts.specterops.io/shadow-credentials-abusing-key-trust-account-mapping-for-takeover-8ee1a53566ab).

Leveraging PKINIT authentication and the U2U extension, we can obtain the machine account's hash. This step marks an essential milestone in our quest for privilege escalation.

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/24bed079-064e-48f8-a47f-589390ae665f)

After extracting the Machine account hash, we can forge a silver ticket on the cifs service using Impacket’s ticketer, for that we need DomainSID and FQDN of domain.

Using rpcclient and crackmapexec to gather DomainSID and FQDN of domain.

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/53768d54-5dae-4a17-85e3-18162a50f22e)

After, grabbing the required domain information, we can now forge silver ticket using Impacket’s ticketer using machine hash of CA$.

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/04e68160-d08b-4969-aa35-28acd0106c25)

## **Upgrading to NT AUTHORITY SYSTEM**

After getting the silver ticket as Administrator User on CA machine, exported it into memory and now can use psexec to connect to it as NT Authority SYSTEM privileges on CA machine.

![image](https://github.com/Redfox-Secuirty/Unleashing-the-Potential-of-Certificates-for-Privilege-Escalation/assets/173128884/512f79e5-0e25-4a46-8948-ada9724cb29c)

## **TL;DR**

In conclusion, the CertPotato attack chain showcases the power of certificates in privilege escalation. By carefully exploiting ADCS and PKINIT authentication, we can elevate our privileges from a service account to NT AUTHORITYSYSTEM and gain full control over the compromised machine.

While the CertPotato attack chain presents a potent technique, it is crucial to address the vulnerabilities that allow initial access as virtual or network service accounts. Additionally, leveraging gMSA and sMSA accounts for sensitive servers can provide enhanced security. However, Active Directory permissions for these accounts must be correctly set to prevent easy pivoted access on an internal network in case of compromise.

CertPotato emphasizes the need to stay vigilant and proactive in cybersecurity, providing organizations with an effective means of fortifying their defences against potential threats. Understanding certificate-based privilege escalation techniques enables companies to strengthen their defences against malicious actors trying to gain unwarranted entry to critical systems.

Remember, cybersecurity is constantly developing; keeping abreast of developments is paramount to safeguarding digital assets. So, continue exploring, learning, and protecting yours today!

"In the realm of privilege escalation, certificates hold the key to unlocking new levels of access. Through the CertPotato attack chain, we can harness the power of ADCS and PKINIT authentication to elevate our privileges and assume control over machines. 

