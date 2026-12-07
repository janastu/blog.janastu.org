---
layout: post
title:  "COWMesh Updates"
excerpt: "Maintaining and securing the Durgadahalli COWMesh infrastructure"
author: janastu
featured: true
image: https://blog.janastu.org/assets/images/monkeyConnection.jpeg
toc: false
comments: true
tags: [COWMesh, communuty networks, networks, internet access, community]
---
# Durgadahalli COWMesh: maintaining and securing the infrastructure

Over this year, we have been working on several aspects of our community-owned Wi-Fi mesh (COWMesh) network that serves nearby villages around the Devarayanadurga hill in Karnataka. Here are some of the updates from this work.

## Restoring and strengthening COWMesh in Durgadahalli

### Internet access for villages via COWMesh

The Durgadahalli community-owned WiFi mesh has been serving nearby villages at the foothills of Devarayanadurga for many years. The hilly terrain and forest in this area make it difficult to establish wireless line of sight between locations. 


When we first began working here, these villages had no internet connectivity. During COVID, when schools shut down physical classes and the government moved schooling online, children in these villages had no way to continue their education. While online classes may have worked for children in cities, children in remote areas without internet access were left out.


That's when we brought internet from the nearest city, Tumkur, about 20 km away, over a wireless hop to the hilltop (using Ubiquity Powerbeam routers on both sides; the line of sight distance is over 10 km) and then down to three villages (using Ubiquity lightbeam). We also provided computers at a few locations in the villages so that children could attend online classes and continue their schooling. This connection continued to serve the villages over the following years. 


A few years after COVID, limited mobile coverage became available in some parts of the villages, but COWMesh remained an important way for many to access the internet. Today, although limited broadband and mobile coverage exists, many people cannot afford these connections or can afford only very small monthly data allowances. The community mesh, which is currently active in the Halekote hamlet and Thimanayakahalli village (and in Sathgatta on the other side of the hill in a separate mesh), continues to be important in making internet access available to them. Thimanayakahalli, which is home to a lower socioeconomic community, is an important focus for us, and we plan to add additional nodes here to serve this community.


### Ravemill goes down

This year, we faced several challenges in maintaining the mesh infrastructure.


First, Ravemill, the building in Tumkur that hosted our ISP router, was demolished. Subsequently, the mesh in the villages lost internet connectivity for some time. We also faced challenges with one of the sites where we had placed a mesh node that connected a key part of the network in the Halekote hamlet to the rest of the mesh


![Ravemill](/assets/images/collageRavemillCropped.png)


Picture: Left – The ravemill building. Right – An old photo of Dinesh and Shalini setting up equipment on the roof.


![Cables Down](/assets/images/DownRavemill.gif)


Picture: This year, our cables came down out at Ravemill


On top of this, our outdoor installations had taken a beating from the forces of nature. Squirrels, monkeys, strong winds and other environmental factors had damaged some of our equipment and affected the alignment of the routers. We had originally used a few LibreRouters, but their performance had degraded over time. We decided to move towards more affordable OpenWrt-based routers available in the local market, such as TP-Link's CPE 610 and CPE 710.


![Cables Down](/assets/images/elements.png)


Photo Collage: Elements of nature wear down our equipment. Left – The winds leave a router and pole dangling at DD hills. Top right – Monkeys mess up our equipment. Bottom right – Squirrels chew our cables.

![Monkey Business](/assets/images/monkeyBusiness.jpeg)

Picture: Left – Our network specialist Noor attempts to reason with the local monkeys. Right – A monkey works on the ethernet cable connection at DD Hills.


Coincidentally, a couple of months before Ravemill was demolished, a government ISP had introduced connectivity in a few limited areas in our villages. We decided to make use of this new connection to restore internet access to the mesh.


### Line of sight and restoring connectivity


Our approach to establishing connectivity in this area has been to beam wireless connection to the top of Devarayanadurga hill. From there, the villages below are visible, allowing routers in the villages to connect to the hilltop router. We decided to use the new ISP connection at the Halekote hamlet. However, finding a line of sight between a mesh node in Halekote connected to the ISP and the Travellers Bungalow at the hilltop, where the router there is located, proved challenging.


A large boulder on the hill sits directly in the path between the building at the hilltop, where we had negotiated permission to install our routers, and the ISP connection point at Halekote. At other possible locations, trees and dense foliage blocked the line of sight.


After some exploration, we discovered that if we leaned forward from the Travellers Bungalow, we could just about see, with our eyes, a suitable point below (the “Gazebo”) where we could place a router in Halekote. So we mounted our router extending forward from the building, almost as if it were leaning out of the building, to establish a connection to that point. This helped us restore internet connectivity to the mesh.


However, in wireless networking, having a clear path for light (visual line of sight) does not necessarily mean that radio waves have an equally clear path. Wireless signals require an open, oval-shaped volume of space surrounding the direct visual path. This is known as the Fresnel Zone, and it is important for this zone to be free of obstructions to maintain a good wireless connection. 



![Fresnel Zone](/assets/images/aligncollage.png)
Picture: Left – Illustration of Fresnel zone obstruction between the Gazebo and the hilltop routers (created using AI); Right – View of the Gazebo mesh node from the hill top when leaning forward, with the large rock just beside this line of sight


Since the boulder is positioned very close to our direct line of sight, it potentially intrudes into this zone. This seems to have resulted in alignment difficulties and a drop in the internet bandwidth available on the other side of the mesh. Nevertheless, with careful alignment of the routers at both ends, we managed to get a workable connection. We are still exploring ways to improve this link and increase the bandwidth available to our mesh.


This is one of the challenges of building and maintaining a wireless network in an area with difficult terrain and limited resources. Finding a connection and keeping it reliable requires constant experimentation, maintenance and adaptation to the landscape.

![NewMap](/assets/images/NewMap.png)


Picture: The current map of our mesh nodes around Durgadahalli.

### Other COWMesh Deployments


We have COWMesh deployments in other parts of the country in collaboration with local partners, whom we continue to engage with and support. In particular, we have active installations in the remote Nigliri forests in Kotagiri (Tamil Nadu) and Northeast India. 


## Safer internet for rural communities

For people in our rural communities, getting connected to the internet is important as many aspects of everyday life move online. However, due to their limited general and technology literacy, exposure to the internet also brings significant risks.


Many malicious actors try to take advantage of vulnerable users. As rural communities begin using messaging apps such as WhatsApp and Telegram, for example, they may receive malicious links. Clicking on these links can compromise their accounts and devices, which are then used to spread malicious links to their contacts.


There are also significant financial risks as they begin using digital financial services such as UPI and e-commerce. In multiple cases, rural people have lost money in scams, such as those involving promises of government subsidies and agricultural equipment. Rural women face additional risks, including harassment and impersonation. As an organisation facilitating the inclusion of rural communities in the internet, we feel a responsibility to safeguard our users from these risks.


One way of keeping malicious actors away is to filter unwanted connections at the domain name system (DNS) level. DNS is essentially an internet address book. When we visit a website, our device uses DNS to translate the website's domain name into the IP address of the server hosting it. Internet service providers typically operate their own DNS servers, while smaller providers may rely on services offered by larger companies such as Google.


We decided to set up our own DNS service so that we could use it as a checkpoint against potentially malicious websites and services. When a user's device on our mesh attempts to connect to a website or service, our DNS server checks the requested domain against multiple blocklists, which are dynamically maintained by various organisations. If a domain is on one of these lists, the DNS server blocks the connection. 


There is another reason for operating our own DNS service: privacy. DNS requests can reveal a great deal about a person's internet activity, including the websites and services they visit. Large corporations and ISPs may collect and analyse this information. By operating our own DNS server, we reduce these entities’ access to our users' internet activity.


Our DNS service is publicly accessible at [dns.janastu.org](http://dns.janastu.org). People outside the COWMesh network can also configure their devices to use it and benefit from the additional filtering and protection it provides.


## Building a curriculum for community-owned mesh networks


One of the goals of our work is to make communities more capable of operating and maintaining their WiFi mesh infrastructure, rather than depending on external technical teams.


Towards this, we have also been working on putting together a simple curriculum to help people to create and maintain a Wi-Fi mesh network. The COWMesh guide covers practical aspects of setting up a mesh, including guidance on choosing suitable routers, crimping Ethernet cables, and setting up solar power systems for mesh nodes. These are some of the basic skills needed to install and maintain a network, particularly in places where access to electricity and technical support may be limited.


We hope to share these learning materials with our community partners and use them to help community members develop the skills to maintain their local mesh networks.


## Looking ahead


Over the past year, much of our work has involved responding to the practical challenges of keeping the community-owned mesh running. These efforts are part of our larger goal of making connectivity something that communities can access, understand and hopefully manage themselves. 

In the Devarayanadurga area, one of our key focus areas currently is Thimanayakahalli, a low socioeconomic class village that faces many challenges. Our priority in this village is to increase the number of nodes, make the internet more accessible to the community and especially its women (many of whom lack literacy), and help bring out their voices. 


COWMesh is an ongoing experiment in building locally owned and maintained network infrastructure, shaped by the needs and realities of the communities it serves.
<br/>

**Acknowledgement** <br/>This work on securing and extending the COWMesh infrastructure is funded by the **Association for Progressive Communications (APC)** through the project ***Voices from the Forest*** executed by Janastu. The project's aim is to develop feminist infrastructure for rural women and create space for their voices to be heard.


