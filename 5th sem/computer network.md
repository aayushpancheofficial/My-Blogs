# computer network 
## pyqs
### Unit I: Network Basics and Models

1. ⭐ **OSI Model:** Draw and explain the OSI reference model and the functions of each layer.  
    **4 papers:** Nov–Dec 2021, Apr–May 2025, Nov–Dec 2025, Apr–May 2026.
      **Q1. OSI Model: Draw and explain the OSI reference model and the functions of each layer.**

---

**Ans.**

**• Introduction:**

* **OSI (Open Systems Interconnection)** model ko **ISO** (International Organization for Standardization) ne 1984 mein develop kiya tha.
* Yeh ek conceptual framework hai jo samjhata hai ki network par do computers ke beech data kaise transfer hota hai.
* Ismein poore network communication ko **7 layers** mein divide kiya gaya hai.
* **Memory Trick (Bottom to Top):** **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way (Physical, Data Link, Network, Transport, Session, Presentation, Application).

---

**• OSI Reference Model (Diagram)**

```text
   Sender Side (Host A)                                  Receiver Side (Host B)
  +---------------------+                               +---------------------+
  | 7. Application      | <------ User Interface -----> | 7. Application      |  \
  +---------------------+                               +---------------------+   |
  | 6. Presentation     | <---- Format / Encryption --> | 6. Presentation     |   |-- Software Layers
  +---------------------+                               +---------------------+   |
  | 5. Session          | <------ Session Control ----> | 5. Session          |  /
  +---------------------+                               +---------------------+
  | 4. Transport        | <---- Process-to-Process ---> | 4. Transport        |  <-- Heart of OSI
  +---------------------+                               +---------------------+
  | 3. Network          | <------- Host-to-Host ------> | 3. Network          |  \
  +---------------------+                               +---------------------+   |
  | 2. Data Link        | <------- Hop-to-Hop --------> | 2. Data Link        |   |-- Hardware Layers
  +---------------------+                               +---------------------+   |
  | 1. Physical         | <====== Bits (0s & 1s) =====> | 1. Physical         |  /
  +---------------------+       (Transmission Media)    +---------------------+

```

---

**• Functions of Each Layer (Bottom to Top)**

### **1. Physical Layer (Layer 1)**

* **Data Unit:** Bits (`0` aur `1`).
* **Functions:**
* Yeh sabse neeche ki layer hai jo actual hardware (cables, connectors, hubs) se judi hoti hai.
* Yeh binary bits ko electrical, optical (light), ya radio signals mein convert karke wire ya air par transmit karti hai.
* Yeh bit rate (speed), topology (bus, star), aur transmission mode (simplex, half/full duplex) define karti hai.



### **2. Data Link Layer (Layer 2)**

* **Data Unit:** Frames.
* **Functions:**
* Yeh **Hop-to-Hop (Node-to-Node)** delivery karti hai (ek hi local network/LAN ke andar).
* **Framing:** Network layer se aaye packets par header aur trailer lagakar **Frames** banati hai.
* **Physical Addressing:** Devices ko pehchanne ke liye **MAC Address** add karti hai.
* **Error & Flow Control:** CRC ke zariye errors pakadti hai aur sender ki speed control karti hai (Devices: Switch, Bridge).



### **3. Network Layer (Layer 3)**

* **Data Unit:** Packets (Datagrams).
* **Functions:**
* Yeh **Host-to-Host (Source-to-Destination)** delivery karti hai poore internet ke through.
* **Logical Addressing:** Har device ko unique **IP Address** deti hai.
* **Routing:** Source se Destination tak pahunchne ka **sabse best (shortest) path** choose karti hai (Devices: Router).



### **4. Transport Layer (Layer 4)**

* **Data Unit:** Segments (TCP) / Datagrams (UDP).
* **Functions:**
* Ise **Heart of OSI Model** kaha jata hai. Yeh **Process-to-Process** delivery (ek app se doosre app tak) karti hai.
* **Port Addressing:** Sahi application tak data pahunchane ke liye **Port Number** use karti hai.
* **Segmentation & Reassembly:** Bade data ko chhote segments mein todti hai aur receiver par wapas jodti hai.
* **Reliability & Flow Control:** TCP ke zariye error-free delivery aur congestion control deti hai.



### **5. Session Layer (Layer 5)**

* **Data Unit:** Data.
* **Functions:**
* Yeh do devices ke beech communication session ko **establish (start), manage, aur terminate (close)** karti hai.
* **Dialog Control:** Yeh decide karti hai ki communication half-duplex hoga ya full-duplex.
* **Synchronization:** Bade file transfers mein **Checkpoints** add karti hai taaki agar beech mein internet cut jaye, toh file shuru se nahi balki last checkpoint se resume ho.



### **6. Presentation Layer (Layer 6)**

* **Data Unit:** Data.
* **Functions:**
* Ise **Translation Layer** bhi kehte hain kyunki yeh data ke format par kaam karti hai.
* **Translation:** Data ko sender ke format se common network format (jaise ASCII, UTF-8, JPEG) mein badalti hai.
* **Encryption & Decryption:** Security ke liye data ko unreadable code (Ciphertext) mein convert karti hai (e.g., SSL/TLS).
* **Compression:** Data ka size kam karti hai taaki fast transfer ho sake.



### **7. Application Layer (Layer 7)**

* **Data Unit:** Data (Message).
* **Functions:**
* Yeh user ke sabse kareeb ki layer hai jo user aur network ke beech direct interface deti hai.
* Yeh network services (jaise web browsing, email, file transfer) ko applications tak pahunchati hai.
* **Protocols:** HTTP/HTTPS, FTP, SMTP, DNS, IMAP.



---

**• Summary Table (Quick Revision)**

| Layer No. | Layer Name | Data Unit (PDU) | Main Function / Address |
| --- | --- | --- | --- |
| **7** | Application | Data | User interface (HTTP, SMTP, DNS) |
| **6** | Presentation | Data | Encryption, Compression, Format |
| **5** | Session | Data | Session setup & Checkpoints |
| **4** | Transport | Segment | Process-to-Process (Port No., TCP/UDP) |
| **3** | Network | Packet | Routing & IP Addressing (Router) |
| **2** | Data Link | Frame | Framing & MAC Addressing (Switch) |
| **1** | Physical | Bits | Raw bit transmission over cable/air |

---

**• Conclusion**
OSI Reference Model networking ko samajhne aur troubleshoot karne ka standard blueprint hai. Har layer apna specific kaam karke complex network communication ko modular, simple, aur structured banati hai.

    
2. ⭐ **Network Topologies:** Explain the types of network topology, with advantages and disadvantages.  
    **3 papers:** Nov–Dec 2021, Nov–Dec 2025, Apr–May 2026.
    **Q2. Network Topologies: Explain the types of network topology, with advantages and disadvantages.**

---

**Ans.**

**• Introduction:**

* **Network Topology** ka matlab hai kisi computer network ke devices (nodes, computers, switches) aur cables (links) ka **physical ya logical layout (arrangement)**.
* Yeh batata hai ki devices aapas mein kis tarah jude hue hain aur unke beech data kaise flow hota hai.

---

**• Types of Network Topology (6 Main Types)**

### **1. Bus Topology**

* **Structure:** Ismein sabhi computers ek single main cable (**Backbone Cable**) se drop lines aur taps ke zariye jude hote hain. Cable ke dono ends par **Terminators** lage hote hain.

```text
   [PC 1]          [PC 2]          [PC 3]
     |               |               |
  ===+===============+===============+===  <-- Backbone Cable
 (Terminator)                    (Terminator)

```

* **Advantages:**
* Install karna bahut easy aur sasta (low cost) hota hai.
* Chhote networks ke liye kam cable lagti hai.


* **Disadvantages:**
* Agar main **Backbone Cable** kharab ho jaye, toh poora network band ho jata hai.
* Zyada devices jodne par collisions badhte hain aur network slow ho jata hai.



---

### **2. Star Topology**

* **Structure:** Ismein sabhi computers ek central device — jaise **Hub** ya **Switch** — se alag-alag dedicated cables ke zariye jude hote hain. Aajkal ke LANs mein yahi sabse zyada use hoti hai.

```text
         [PC 1]       [PC 2]
            \           /
             [ Switch  ]
            /           \
         [PC 3]       [PC 4]

```

* **Advantages:**
* Ek cable ya ek computer kharab hone par baaki network par koi asar nahi padta.
* Naya device add karna aur fault (kharabi) dhoondhna bahut aasan hai.


* **Disadvantages:**
* Agar central **Hub / Switch** fail ho jaye, toh poora network down ho jata hai.
* Bus topology ke comparison mein zyada cable aur switch ka kharcha lagta hai.



---

### **3. Ring Topology**

* **Structure:** Ismein har device apne aas-paas ke **do devices** se jud kar ek closed circle (**Ring**) banata hai. Data ek hi direction (unidirectional) mein ek computer se doosre computer par ghoomta hai (Token Passing).

```text
        [PC 1] --------> [PC 2]
          ^                |
          |                v
        [PC 4] <-------- [PC 3]

```

* **Advantages:**
* Data ek hi direction mein flow karta hai, isliye **collision nahi hota**.
* Heavy traffic mein bhi Bus topology se better perform karta hai.


* **Disadvantages:**
* Ek bhi cable ya ek computer kharab hone par poora ring toot jata hai aur network ruk jata hai (jab tak Dual Ring na ho).
* Naya device add ya remove karne par poore network ko disturb karna padta hai.



---

### **4. Mesh Topology**

* **Structure:** Ismein network ka har device baaki **sabhi devices** se direct dedicated link ke zariye juda hota hai. Agar $n$ devices hain, toh total links = $\frac{n(n-1)}{2}$ hote hain.

```text
        [PC 1] --------- [PC 2]
          |  \         /  |
          |    \     /    |
          |      \ /      |
          |      / \      |
          |    /     \    |
          |  /         \  |
        [PC 3] --------- [PC 4]

```

* **Advantages:**
* **High Reliability:** Agar ek link kharab ho jaye, toh data doosre raste se chala jata hai (koi downtime nahi).
* Dedicated link hone ki wajah se high speed aur privacy/security milti hai.


* **Disadvantages:**
* Bahut zyada cables aur I/O ports lagne ki wajah se **bahut mehengi (expensive)** hoti hai.
* Installation aur wiring manage karna bahut complex hota hai.



---

### **5. Tree Topology**

* **Structure:** Yeh **Bus** aur **Star** topology ka combination hai jisme devices ek **hierarchical (inverted tree)** structure mein jude hote hain. Ek central Root node se multiple Star networks jude rehte hain.

```text
               [ Root Switch ]
               /             \
        [ Switch 1 ]     [ Switch 2 ]
         /        \       /        \
      [PC 1]    [PC 2] [PC 3]    [PC 4]

```

* **Advantages:**
* Bade networks (jaise college campus, corporate buildings) ko departments mein baant kar manage karna aasan hota hai.
* Network ko expand karna (naye branches jodna) easy hai.


* **Disadvantages:**
* Agar main **Root Switch / Backbone** fail ho jaye, toh neeche ke saare networks disconnect ho jate hain.
* Cables zyada lagti hain aur maintenance thoda complex hota hai.



---

### **6. Hybrid Topology**

* **Structure:** Jab do ya do se zyada alag-alag topologies (jaise **Star + Ring** ya **Star + Mesh**) ko milakar ek bada network banaya jata hai, toh use Hybrid Topology kehte hain.
* **Advantages:**
* Bahut **flexible aur scalable** hota hai — apni zaroorat ke hisaab se design kiya ja sakta hai.
* Reliable hota hai kyunki kisi ek branch ki kharabi poore network ko nahi rokti.


* **Disadvantages:**
* Design aur architecture bahut **complex** hota hai.
* Installation aur hardware cost kaafi high hoti hai.



---

**• Summary Comparison Table**

| Topology | Cost | Reliability | Main Advantage | Main Disadvantage |
| --- | --- | --- | --- | --- |
| **Bus** | Low | Low | Simple & cheap | Backbone fail = All down |
| **Star** | Medium | High | Easy troubleshooting | Central switch fail = All down |
| **Ring** | Medium | Low | No data collisions | Single break stops network |
| **Mesh** | Very High | Very High | No single point of failure | Too many cables & costly |
| **Tree** | High | Medium | Best for large hierarchies | Root failure affects all |
| **Hybrid** | Very High | High | Flexible & scalable | Complex design & costly |

---

**• Conclusion**
Kisi bhi network ke liye best topology uske budget, size, aur reliability requirement par depend karti hai. Chhote aur modern office LANs ke liye **Star Topology** best hai, jabki critical aur high-security networks ke liye **Mesh** ya **Hybrid Topology** use ki jati hai.
    
3. **Guided and Unguided Media:** Compare guided and unguided transmission media, with examples.  
    **2 papers:** Nov–Dec 2021, Apr–May 2025.
    **Q3. Guided and Unguided Media: Compare guided and unguided transmission media, with examples.**

---

**Ans.**

**• Introduction:**

* **Transmission Media** Physical Layer (Layer 1) ka woh rasta (channel) hai jiske zariye data signals (bits) sender se receiver tak travel karte hain.
* Ise **2 main categories** mein baanta gaya hai:
1. **Guided Media (Wired):** Jisme signals ek physical wire ya cable ke andar travel karte hain.
2. **Unguided Media (Wireless):** Jisme signals bina kisi wire ke hawa (air) ya space mein electromagnetic waves ke roop mein travel karte hain.



---

**• Diagram (Classification of Transmission Media)**

```text
                        [ Transmission Media ]
                         /                  \
                        /                    \
        [ Guided Media (Wired) ]      [ Unguided Media (Wireless) ]
           /       |        \              /        |         \
          /        |         \            /         |          \
   Twisted Pair  Coaxial   Optical    Radio     Microwave    Infrared
      Cable       Cable     Fiber     Waves       Waves        Waves

```

---

### **1. Guided Media (Wired Media)**

* Ismein data ko ek fixed physical path (cable) ke andar guide kiya jata hai. Yeh high speed aur security deta hai.
* **Examples:**
1. **Twisted Pair Cable:** Do insulated copper wires aapas mein lipat kar (twisted) banayi jati hain taaki interference (crosstalk) kam ho.
* *Types:* **UTP** (Unshielded — LAN cables) aur **STP** (Shielded).


2. **Coaxial Cable:** Ismein beech mein ek thick copper core hota hai jiske upar insulation aur metallic shield hoti hai.
* *Use:* Cable TV aur purane broadband connections mein.


3. **Optical Fiber Cable:** Yeh glass ya plastic ke patle fibers se bani hoti hai aur electrical signals ki jagah **Light Pulses** mein data bhejti hai.
* *Use:* Sabse fast speed aur long-distance internet backbones ke liye.





---

### **2. Unguided Media (Wireless Media)**

* Ismein koi physical wire nahi hoti; signals antennas ke zariye air/vacuum mein broadcast kiye jate hain.
* **Examples:**
1. **Radio Waves:** Yeh **omnidirectional** (charo dishaon mein) failti hain aur deewaron ko paar kar sakti hain.
* *Use:* FM Radio, Wi-Fi, Bluetooth, aur Mobile networks.


2. **Microwaves:** Yeh **unidirectional** (seedhi line — Line-of-Sight) mein travel karti hain, isliye sender aur receiver antennas ko aamne-saamne rakhna padta hai.
* *Use:* Satellite communication aur cellular towers ke beech.


3. **Infrared Waves:** Yeh bahut short range ke liye hoti hain aur deewaron ko paar **nahi** kar sakti.
* *Use:* TV Remote controls aur wireless mouse/keyboards.





---

**• Comparison: Guided vs Unguided Media**

| Feature | Guided Media (Wired) | Unguided Media (Wireless) |
| --- | --- | --- |
| **Medium / Path** | Physical cables/wires use hoti hain. | Air / Vacuum (wireless waves) use hoti hain. |
| **Signal Direction** | Directed (Sirf cable ke andar hi jata hai). | Undirected (Hawa mein failta hai). |
| **Speed & Bandwidth** | **High** (khaas kar Optical Fiber mein). | **Medium / Low** (Guided ke comparison mein). |
| **Security** | **High** (Cable kaat kar hi data chura sakte hain). | **Low** (Signals ko hawa mein intercept kiya ja sakta hai). |
| **Interference / Noise** | Kam (Shielding se bachaya ja sakta hai). | Zyada (Weather, walls, aur doosre signals se asar padta hai). |
| **Mobility (Movement)** | **No** (Devices wire se bandhe rehte hain). | **Yes** (Chalte-phirte bhi connect reh sakte hain). |
| **Installation Cost** | High (Bade areas mein cable bichhana mehenga hai). | Low (Towers/routers lagane ke baad easy coverage). |
| **Examples** | Twisted Pair, Coaxial, Optical Fiber. | Radio Waves, Microwaves, Infrared. |

---

**• Conclusion**
**Guided Media** aur **Unguided Media** dono modern networking ke liye zaroori hain. Jahan high speed, stability, aur security chahiye (jaise servers, data centers, office LANs) wahan **Guided Media** best hai, aur jahan mobility aur easy connectivity chahiye (jaise smartphones, laptops, remote areas) wahan **Unguided Media** use hota hai.

    
4. **Network Architecture:** Define network architecture and explain it with a diagram.  
    **1 paper:** Apr–May 2025.
     
**Q4. Network Architecture: Define network architecture and explain it with a diagram.**

---

**Ans.**

**• Definition:**

* **Network Architecture** ka matlab hai kisi computer network ka **complete design aur blueprint**, jo yeh define karta hai ki network ke hardware devices, software, cables/wireless links, aur protocols kaise organized hain aur computers aapas mein data aur resources kaise share karenge.
* Architecture ke basis par computer networks ko **2 main types** mein baanta gaya hai:
1. **Peer-to-Peer (P2P) Architecture**
2. **Client-Server Architecture**



---

### **1. Peer-to-Peer (P2P) Network Architecture**

* **Concept:** Is architecture mein sabhi computers (**Peers**) ke paas **equal power aur responsibility** hoti hai. Koi ek central server nahi hota; har computer ek hi samay par Client (data lene wala) aur Server (data dene wala) dono ka kaam kar sakta hai.
* **Use:** Chhote networks (ghar ya chhote office — 2 se 10 computers) ke liye best hota hai.

**Diagram:**

```text
        [ Computer A ] <----------------> [ Computer B ]
              ^                                   ^
              | \                               / |
              |   \                           /   |
              |     \                       /     |
              |       v                   v       |
              |         [ Computer E ]            |
              |       ^                   ^       |
              |     /                       \     |
              |   /                           \   |
              v /                               \ v
        [ Computer C ] <----------------> [ Computer D ]

```

* **Advantages:**
* Setup karna bahut **aasan aur sasta** hota hai (mehange server ya network OS ki zaroorat nahi).
* Agar ek computer kharab ho jaye, toh baaki network kaam karta rehta hai.


* **Disadvantages:**
* **Security kam** hoti hai kyunki har computer ka apna alag control hota hai.
* Central backup nahi hota aur bade networks (50+ PCs) ke liye suitable nahi hai.



---

### **2. Client-Server Network Architecture**

* **Concept:** Is architecture mein ek powerful central computer hota hai jise **Server** kehte hain, jo saare resources (files, database, printers, websites) ko store aur manage karta hai. Baaki sabhi devices (**Clients** — laptops, mobiles) server se services ke liye **Request** bhejte hain aur server unhe **Response** deta hai.
* **Use:** Internet, banking, colleges, aur badi companies mein yahi architecture use hota hai.

**Diagram:**

```text
        [ Client 1 ]         [ Client 2 ]         [ Client 3 ]
             |                    |                    |
             |  (Request)         |  (Request)         |  (Request)
             v                    v                    v
      +-------------------------------------------------------+
      |                       INTERNET                        |
      +-------------------------------------------------------+
                                  |
                                  v
                        [ Central Server ]
                    (Data, Files & Services)

```

* **Advantages:**
* **High Security:** Server par central password aur security rules lagaye ja sakte hain.
* **Centralized Backup:** Saara data ek hi jagah server par safe rehta hai, isliye backup lena easy hai.
* **Scalable:** Ismein hazaron clients ko aasani se joda ja sakta hai.


* **Disadvantages:**
* Dedicated Server aur software kharidne ki wajah se **setup mehenga (expensive)** hota hai.
* **Single Point of Failure:** Agar main Server down ho jaye, toh kisi bhi client ko service nahi mil pati.



---

**• Comparison: Peer-to-Peer vs Client-Server**

| Feature | Peer-to-Peer (P2P) | Client-Server |
| --- | --- | --- |
| **Central Server** | Nahi hota (Sab equal hain). | Ek dedicated central Server hota hai. |
| **Cost** | Sasta (Low cost). | Mehenga (High cost). |
| **Security** | Low (Kam secure). | High (Strong centralized security). |
| **Data Storage** | Har computer par alag-alag (Decentralized). | Ek hi central Server par (Centralized). |
| **Best For** | Chhote networks (< 10 devices). | Bade networks, Internet, Enterprises. |

---

**• Conclusion**
Network Architecture kisi bhi network ki working aur efficiency तय karta hai. Chhote aur low-budget setups ke liye **Peer-to-Peer Architecture** simple aur best hai, jabki badi organizations aur internet services ke liye high security aur management dene wala **Client-Server Architecture** use kiya jata hai.
    
5. **LAN, MAN and WAN:** Compare these networks by coverage, ownership, speed, and examples.  
    **1 paper:** Nov–Dec 2025.
    **Q5. LAN, MAN and WAN: Compare these networks by coverage, ownership, speed, and examples.**

---

**Ans.**

**• Introduction:**

* Geographical area (coverage) aur size ke basis par computer networks ko **3 main categories** mein baanta gaya hai:
1. **LAN (Local Area Network)**
2. **MAN (Metropolitan Area Network)**
3. **WAN (Wide Area Network)**



---

**• Diagram (Coverage Hierarchy)**

```text
  +-------------------------------------------------------------------+
  |  WAN (Wide Area Network — Countries / Whole World / Internet)     |
  |                                                                   |
  |   +-----------------------------------------------------------+   |
  |   |  MAN (Metropolitan Area Network — Within a City / Town)   |   |
  |   |                                                           |   |
  |   |   +-----------------------+   +-----------------------+   |   |
  |   |   | LAN (Room / Building) |   | LAN (Office / Campus) |   |   |
  |   |   +-----------------------+   +-----------------------+   |   |
  |   +-----------------------------------------------------------+   |
  +-------------------------------------------------------------------+

```

---

### **1. LAN (Local Area Network)**

* **Coverage:** Yeh sabse chhota network hota hai jo ek room, ghar, office building, ya school/college campus (up to a few kilometers) tak faila hota hai.
* **Ownership:** **Private** — Kisi ek person, school, ya company ka khud ka network hota hai.
* **Speed:** **Very High** (100 Mbps se 10 Gbps tak) kyunki devices paas-paas hote hain aur congestion kam hota hai.
* **Examples:** Home Wi-Fi network, College Computer Lab, Office Ethernet network.

### **2. MAN (Metropolitan Area Network)**

* **Coverage:** Yeh LAN se bada aur WAN se chhota hota hai; yeh ek **poore shehar (City)** ya town (10 km se 50 km tak) ko cover karta hai. Ismein kai LANs aapas mein jude hote hain.
* **Ownership:** **Private ya Public** — Aksar telecom companies, local cable operators, ya city government ise own aur manage karti hain.
* **Speed:** **Moderate to High** (10 Mbps se 1 Gbps tak), jo LAN se thodi kam par WAN se zyada hoti hai.
* **Examples:** City Cable TV network, ek hi shehar mein kisi bank ki sabhi branches ko jodne wala network.

### **3. WAN (Wide Area Network)**

* **Coverage:** Yeh sabse bada network hai jo countries, continents, ya **poori duniya (Global)** ko cover karta hai. Yeh hazaron LANs aur MANs ko aapas mein jodta hai.
* **Ownership:** **Public / Distributed** — Kisi ek insaan ya company ka is par poora control nahi hota; kai ISPs, telecom companies, aur governments milkar ise chalate hain.
* **Speed:** **Low to Moderate** (LAN aur MAN ke comparison mein slow) kyunki data bahut lambi doori aur kai routers/satellites se hokar guzarta hai.
* **Examples:** **The Internet** (duniya ka sabse bada WAN), ATM banking network across the country, 4G/5G cellular networks.

---

**• Comparison Table: LAN vs MAN vs WAN**

| Feature | LAN (Local Area Network) | MAN (Metropolitan Area Network) | WAN (Wide Area Network) |
| --- | --- | --- | --- |
| **Full Form** | Local Area Network | Metropolitan Area Network | Wide Area Network |
| **Coverage Area** | Chhota area (Room, Building, Campus — up to 2-5 km) | Medium area (Ek poora City / Town — up to 50 km) | Bahut bada area (Countries / Whole World) |
| **Ownership** | **Private** (Single person ya organization) | **Private or Public** (Telecom / Local operator) | **Public / Shared** (Multiple ISPs & Governments) |
| **Data Speed** | **Very High** (100 Mbps – 10 Gbps) | **Moderate / High** (10 Mbps – 1 Gbps) | **Low / Moderate** (1 Mbps – few hundred Mbps) |
| **Propagation Delay** | Bahut kam (Low latency) | Moderate | Zyada (High latency due to long distance) |
| **Setup & Maintenance Cost** | **Low** (Sasta aur easy setup) | **Moderate** | **Very High** (Optical fibers, satellites, routers) |
| **Technologies Used** | Ethernet (IEEE 802.3), Wi-Fi | FDDI, Metro Ethernet, Cable TV | MPLS, Leased Lines, Satellite, 4G/5G |
| **Examples** | Home Wi-Fi, Office LAN, College Lab | City Cable TV Network | **Internet**, National Bank ATM Network |

---

**• Conclusion**
**LAN, MAN, aur WAN** apni coverage aur zaroorat ke hisaab se alag-alag kaam aate hain. Ek building ke andar fast connectivity ke liye **LAN**, ek shehar ke networks ko jodne ke liye **MAN**, aur poori duniya ko aapas mein connect karne ke liye **WAN (Internet)** use hota hai.

### Unit II: Data Link Layer

1. ⭐ **HDLC:** What is HDLC? Explain its features, frame types, and operation.  
    **3 papers:** Nov–Dec 2021, Apr–May 2025, Apr–May 2026.
     **Q1. What is HDLC? Explain its features, frame types, and operations.**

---

**Ans.**

**• Introduction:**

* **HDLC (High-Level Data Link Control)** ek **bit-oriented** Data Link Layer (Layer 2) protocol hai jise ISO ne develop kiya hai.
* Yeh point-to-point aur multipoint dono links par reliable aur error-free data transfer karne ke kaam aata hai.
* Aaj ke modern protocols (jaise PPP) ka base HDLC hi hai.

---

**• Features of HDLC**

* **Bit-Oriented:**
* HDLC data ko characters (bytes) ki jagah **bits (0s aur 1s)** ke form mein treat karta hai, jisse kisi bhi tarah ka data (text, image, audio) aasani se bheja ja sakta hai.


* **Bit Stuffing:**
* Frame ke start aur end mein ek special flag pattern (`01111110`) hota hai.
* Agar asli data ke andar lagatar paanch `1` (`11111`) aa jayein, toh sender ek extra `0` insert (**Bit Stuffing**) kar deta hai taaki receiver use flag samajh kar confuse na ho. Receiver side par yeh `0` hata diya jata hai.


* **Error Detection:**
* HDLC frame mein **FCS (Frame Check Sequence)** field hoti hai jo **CRC (Cyclic Redundancy Check)** ka use karke transmission mein hone wale errors ko pakadti hai.


* **Flow & Error Control:**
* Yeh **Sliding Window Protocol** (Go-Back-N aur Selective Repeat ARQ) ka use karke sender ki speed control karta hai (Flow Control) aur lost ya corrupt frames ko dobara bhejta hai (Error Control).


* **Full-Duplex Communication:**
* Ismein dono devices ek hi samay par data send aur receive kar sakte hain (Piggybacking ka use karke data ke saath hi ACK bhej diya jata hai).



---

**• HDLC Frame Format**

Har HDLC frame mein **6 main fields** hoti hain:

```text
+----------+----------+----------+-------------------------+----------+----------+
|   Flag   | Address  | Control  |   Information (Data)    |   FCS    |   Flag   |
| (8 bits) | (8 bits) | (8/16 b) |    (Variable Length)    | (16/32b) | (8 bits) |
+----------+----------+----------+-------------------------+----------+----------+
 01111110                                                                01111110

```

1. **Flag (`01111110`):** Frame ki shuruat (Start) aur ant (End) batata hai.
2. **Address:** Receiver (Secondary station) ka address batata hai.
3. **Control:** Yeh batata hai ki frame kis type ka hai (I, S, ya U) aur ismein sequence numbers hote hain.
4. **Information (Data):** Ismein upper layer (Network layer) se aaya hua asli data hota hai (sirf I-frame mein hota hai).
5. **FCS (Frame Check Sequence):** Error detection ke liye CRC bits hoti hain.

---

**• Frame Types (3 Types)**

Control field ke starting bits ke basis par HDLC frames **3 tarah** ke hote hain:

1. **I-Frame (Information Frame):**
* **First Bit:** `0` se start hota hai.
* **Kaam:** Asli user data transfer karne ke liye use hota hai. Ismein piggybacked acknowledgement (`N(R)`) bhi ja sakta hai.


```text
+---+-----------+-----+-----------+
| 0 |   N(S)    | P/F |   N(R)    |   (N(S) = Send Seq No., N(R) = Ack No.)
+---+-----------+-----+-----------+

```


2. **S-Frame (Supervisory Frame):**
* **First 2 Bits:** `10` se start hota hai.
* **Kaam:** Flow control aur Error control ke liye use hota hai (jaise ACK bhejna ya frame resend karne ko kehna). Ismein data field nahi hoti.


```text
+---+---+---------+-----+-----------+
| 1 | 0 | Code(2) | P/F |   N(R)    |   (Code: RR, RNR, REJ, SREJ)
+---+---+---------+-----+-----------+

```


3. **U-Frame (Unnumbered Frame):**
* **First 2 Bits:** `11` se start hota hai.
* **Kaam:** Link management ke liye use hota hai — jaise connection banana (Setup) aur connection todna (Disconnect).


```text
+---+---+---------+-----+-----------+
| 1 | 1 | Code(2) | P/F |  Code(3)  |   (SABM, UA, DISC)
+---+---+---------+-----+-----------+

```



---

**• Operation of HDLC (3 Phases)**

HDLC ka operation **3 simple phases** mein poora hota hai:

```text
   Station A                                           Station B
       |                                                   |
       |  1. SABM (U-Frame) [Connection Req]               |  Phase 1:
       | ------------------------------------------------> |  Link Setup
       |  2. UA (U-Frame) [Connection Accepted]            |
       | <------------------------------------------------ |
       |                                                   |
       |  3. I-Frame: N(S)=0, N(R)=0 [Data 0]              |  Phase 2:
       | ------------------------------------------------> |  Data Transfer
       |  4. I-Frame: N(S)=1, N(R)=0 [Data 1]              |
       | ------------------------------------------------> |
       |  5. S-Frame: RR, N(R)=2 [Ack for 0 & 1]           |
       | <------------------------------------------------ |
       |                                                   |
       |  6. DISC (U-Frame) [Disconnect Req]               |  Phase 3:
       | ------------------------------------------------> |  Disconnect
       |  7. UA (U-Frame) [Disconnect Confirmed]           |
       | <------------------------------------------------ |

```

1. **Phase 1: Link Setup (Connection Banana):**
* Station A ek U-frame **`SABM`** (Set Asynchronous Balanced Mode) bhej kar connection ki request karta hai.
* Station B **`UA`** (Unnumbered Acknowledgement) bhej kar connection accept karta hai.


2. **Phase 2: Data Transfer (Data Bhejna):**
* Station A **`I-Frames`** ke zariye data bhejta hai (`N(S)=0`, `N(S)=1`).
* Station B **`S-Frame (RR - Receive Ready)`** (`N(R)=2`) bhej kar confirm karta hai ki dono frames mil gaye hain aur woh agla frame (2) receive karne ke liye ready hai.


3. **Phase 3: Disconnect (Connection Todna):**
* Data transfer poora hone par Station A **`DISC`** (Disconnect) frame bhejta hai.
* Station B **`UA`** bhej kar confirm karta hai aur link close ho jata hai.





---

**• Conclusion**
HDLC Data Link Layer ka ek foundation protocol hai. Apne bit-stuffing, CRC error detection, aur 3-phase operation ki wajah se yeh do devices ke beech ek reliable aur structured communication provide karta hai.
    
2. ⭐ **ARQ and Sliding Window:** Explain sliding-window error control and protocols such as Stop-and-Wait, Go-Back-N, or Selective Repeat.  
    **3 papers:** Nov–Dec 2021, Nov–Dec 2025, Apr–May 2026.
     **Q2. Explain Sliding-Window Error Control and ARQ Protocols (Stop-and-Wait, Go-Back-N, and Selective Repeat).**

---

**Ans.**

**• Introduction:**

* Data Link Layer par data transfer karte samay frames lost ya corrupt ho sakte hain. In errors ko theek karne ke liye **ARQ (Automatic Repeat Request)** protocols use hote hain.
* **Sliding Window Concept:** Ismein sender aur receiver dono ke paas ek imaginary box (**Window**) hota hai jo batata hai ki bina ACK ka intezar kiye ek saath kitne frames bheje ya receive kiye ja sakte hain.
* Jaise-jaise frames ka ACK milta jata hai, yeh window aage **slide** hoti jati hai, jisse network speed (efficiency) badh jati hai.

---

**• 3 Main ARQ Protocols**

### **1. Stop-and-Wait ARQ**

* **Concept:** Ismein Sender window size = **1** aur Receiver window size = **1** hota hai.
* **Working:**
* Sender ek frame bhejta hai aur **ruk (Stop)** jata hai.
* Jab tak Receiver se **ACK** nahi mil jata, sender agla frame nahi bhejta.
* Agar ek fixed time (**Timeout**) tak ACK nahi aata, toh sender usi frame ko dobara bhejta hai.


* **Limitation:** Bahut slow hota hai kyunki ek frame bhej kar har baar wait karna padta hai.

**Diagram:**

```text
   Sender                                   Receiver
     |  1. Frame 0                             |
     | --------------------------------------> |
     |  2. ACK 1                               |
     | <-------------------------------------- |
     |  3. Frame 1 (Lost X)                    |
     | -------------------X                    |
     |  [Timeout]                              |
     |  4. Resend Frame 1                      |
     | --------------------------------------> |
     |  5. ACK 0                               |
     | <-------------------------------------- |

```

---

### **2. Go-Back-N ARQ**

* **Concept:** Ismein Sender window size = **$N$** (e.g., 4) aur Receiver window size = **1** hota hai.
* **Working:**
* Sender bina ACK ka wait kiye ek saath **$N$ frames** bhej sakta hai.
* Receiver sirf **in-order (sequence se)** frames hi accept karta hai.
* **Error Handling:** Agar beech ka koi ek frame (jaise Frame 1) lost ya corrupt ho jaye, toh receiver uske baad aane wale sabhi frames (Frame 2, 3) ko **discard (reject)** kar deta hai.
* Sender timeout hone par wapas **us lost frame par jata hai (Go-Back-N)** aur uske baad ke saare frames dobara bhejta hai.



**Diagram (Window Size N = 3):**

```text
   Sender                                   Receiver
     |  1. Frame 0                             |
     | --------------------------------------> | (Accepted)
     |  2. Frame 1 (Lost X)                    |
     | -------------------X                    |
     |  3. Frame 2                             |
     | --------------------------------------> | (Discarded - Out of order!)
     |  [Timeout for Frame 1]                  |
     |  4. Resend Frame 1                      |
     | --------------------------------------> | (Accepted)
     |  5. Resend Frame 2                      |
     | --------------------------------------> | (Accepted)

```

---

### **3. Selective Repeat ARQ**

* **Concept:** Ismein Sender window size = **$N$** aur Receiver window size = **$N$** (dono barabar) hote hain.
* **Working:**
* Yeh Go-Back-N ki kami ko door karta hai. Ismein receiver **out-of-order frames** ko bhi accept karke apne buffer mein store kar leta hai.
* **Error Handling:** Agar koi frame (jaise Frame 1) lost ho jaye, toh receiver ek **NAK (Negative Acknowledgement)** bhejta hai.
* Sender saare frames dobara bhejne ki jagah **sirf wahi kharab/lost frame (Selectively)** dobara bhejta hai.


* **Advantage:** Bandwidth waste nahi hoti, sabse fast aur efficient ARQ protocol hai.

**Diagram (Window Size N = 3):**

```text
   Sender                                   Receiver
     |  1. Frame 0                             |
     | --------------------------------------> | (Accepted)
     |  2. Frame 1 (Lost X)                    |
     | -------------------X                    |
     |  3. Frame 2                             |
     | --------------------------------------> | (Stored in Buffer)
     |  4. NAK 1 (Send only Frame 1)           |
     | <-------------------------------------- |
     |  5. Resend ONLY Frame 1                 |
     | --------------------------------------> | (Accepted & Sorted: 0,1,2)

```

---

**• Comparison Table (Quick Diff)**

| Feature | Stop-and-Wait | Go-Back-N | Selective Repeat |
| --- | --- | --- | --- |
| **Sender Window Size** | 1 | $N$ | $N$ |
| **Receiver Window Size** | 1 | 1 | $N$ |
| **Out-of-Order Frames** | Not possible | Discarded (Rejected) | Accepted & Buffered |
| **Retransmission** | Single lost frame | Lost frame + all after it | **Only** the lost frame |
| **Efficiency / Speed** | Very Low (Slowest) | Medium | High (Fastest) |
| **Complexity** | Very Simple | Moderate | Complex (Needs sorting) |

---

**• Conclusion**
Sliding Window ARQ protocols network ki efficiency aur reliability dono badhate hain. **Stop-and-Wait** simple hai par slow hai, **Go-Back-N** pipelining deta hai par bandwidth waste karta hai, jabki **Selective Repeat** sirf lost frame ko resend karke best performance deta hai.

    
3. **ATM:** Explain the ATM reference model and its layers.  
    **2 papers:** Nov–Dec 2021, Apr–May 2025.
     **Q3. ATM: Explain the ATM reference model and its layers.**

---

**Ans.**

**• Introduction:**

* **ATM (Asynchronous Transfer Mode)** ek high-speed networking technology hai jo ek hi network par **Voice, Video, aur Data** teeno ko ek saath fast speed se transfer karne ke liye banayi gayi hai.
* Normal packets (variable size) ki jagah ATM fixed-size chhote packets use karta hai jinhe **Cells** kehte hain.
* **ATM Cell Size:** Fixed **53 Bytes** (**5 Bytes Header** + **48 Bytes Payload/Data**).
* Yeh connection-oriented (Virtual Circuits) aur cell-switching technology par kaam karta hai.

---

**• ATM Reference Model (3D Cube Architecture)**

ATM model OSI model se thoda alag hota hai. Ismein **3 Layers** aur **3 Planes** hote hain:

```text
                 +-----------------------------------+
                 |       Upper Layers (User Data)    |
                 +-----------------------------------+
                 |   ATM Adaptation Layer (AAL)      |  <-- 3. Layer 3 (SAR + CS)
                 +-----------------------------------+
                 |            ATM Layer              |  <-- 2. Layer 2 (53-byte Cell)
                 +-----------------------------------+
                 |          Physical Layer           |  <-- 1. Layer 1 (Bits / Wire)
                 +-----------------------------------+
                  \          \           \
                   \          \           \
              [User Plane] [Control] [Management]
                            [Plane]    [Plane]

```

---

**• Layers of ATM Reference Model (3 Main Layers)**

### **1. Physical Layer (Bottom Layer)**

* Yeh sabse neeche ki layer hai jo actual hardware (optical fiber, twisted pair cable) aur bits (`0` aur `1`) ke transmission ko handle karti hai.
* **Iske 2 Sub-layers hote hain:**
* **PMD (Physical Medium Dependent):** Bits ko physical signals (light/electrical) mein badal kar wire par bhejta hai aur timing manage karta hai.
* **TC (Transmission Convergence):** ATM cells ko bits ke stream mein convert karta hai, **HEC (Header Error Control)** generate/check karta hai, aur cell boundaries pehchanta hai.



### **2. ATM Layer (Middle Layer)**

* Yeh ATM network ka core hai (OSI ke Data Link + Network layer jaisa kaam karta hai).
* **Main Functions:**
* **Cell Construction:** Upper layer se 48 bytes ka data lekar usmein **5-byte ATM Header** lagata hai aur 53-byte ka cell banata hai.
* **Routing & Switching:** Header mein **VPI (Virtual Path Identifier)** aur **VCI (Virtual Channel Identifier)** ka use karke cells ko sahi raaste (switches) se destination tak pahunchata hai.
* **Multiplexing / Demultiplexing:** Alag-alag connections ke cells ko ek line par combine karta hai aur receiver par alag karta hai.



### **3. ATM Adaptation Layer (AAL) (Top Layer)**

* Yeh layer upper layers (applications) aur ATM layer ke beech bridge ka kaam karti hai.
* Kyunki applications ka data bada aur variable size ka hota hai (jaise file, video), AAL use chhote **48-byte pieces** mein todta hai taaki ATM layer use carry kar sake.
* **Iske 2 Sub-layers hote hain:**
* **CS (Convergence Sublayer):** Service-dependent kaam karta hai (jaise error handling, timing recovery for voice/video).
* **SAR (Segmentation and Reassembly):**
* **Sender side:** Bade data ko 48-byte ke chunks mein todta (**Segmentation**) hai.
* **Receiver side:** 48-byte chunks ko wapas jod kar original data banata (**Reassembly**) hai.





*(Note: Traffic ke hisaab se AAL ke types hote hain — AAL1 for Constant Bit Rate/Voice, AAL2 for Variable Bit Rate/Video, AAL3/4 & AAL5 for Computer Data).*

---

**• Three Planes of ATM Model**

1. **User Plane:** Asli user data transfer, flow control, aur error recovery handle karta hai.
2. **Control Plane:** Signaling ka kaam karta hai — jaise Virtual Connection banana (call setup) aur todna (call release).
3. **Management Plane:** Poore system aur baaki planes ke beech coordination aur network monitoring (Layer Management & Plane Management) karta hai.

---

**• Conclusion**
ATM Reference Model apne **53-byte fixed cell size** aur **3-layer architecture** (Physical, ATM, AAL) ki wajah se bahut kam delay aur high speed deta hai, jisse voice, video, aur data ek hi network par smoothly transfer ho pate hain.

    
4. **Error Detection:** Describe error-detection techniques and explain one with an example.  
    **1 paper:** Nov–Dec 2025.
      **Q4. Error Detection: Describe error-detection techniques and explain one with an example.**

---

**Ans.**

**• Introduction:**

* Jab data network par ek device se doosre device tak travel karta hai, toh noise ya interference ki wajah se bits (`0` se `1` ya `1` se `0`) badal sakti hain. Ise **Transmission Error** kehte hain.
* **Error Detection** ka matlab hai receiver side par yeh pata lagana ki aaya hua data sahi hai ya corrupt ho chuka hai.
* Iske liye sender asli data ke saath kuch extra bits (**Redundant Bits**) jod kar bhejta hai.

---

**• Error-Detection Techniques (3 Main Methods)**

### **1. Parity Check (VRC - Vertical Redundancy Check)**

* Yeh sabse simple error-detection technique hai.
* Ismein sender data ke saath **1 extra bit (Parity Bit)** jodta hai taaki poore data mein `1`s ki total sankhya **Even** (Even Parity) ya **Odd** (Odd Parity) ban jaye.
* **Example (Even Parity):** Agar data `1011001` hai (isme chaar `1`s hain, jo pehle se even hai), toh parity bit `0` hogi -> `10110010`.
* **Limitation:** Yeh sirf single-bit error pakad sakta hai; agar 2 bits ek saath badal jayein, toh yeh fail ho jata hai.

### **2. Checksum**

* Yeh method mostly **Transport Layer (TCP/UDP)** aur **Network Layer (IP)** mein use hota hai.
* **Sender Side:** Data ko equal size ke segments (chunks) mein baanta jata hai, sabko binary addition se joda jata hai, aur final sum ka **1's Complement** nikal kar use **Checksum** ke roop mein data ke saath bhej diya jata hai.
* **Receiver Side:** Receiver saare data chunks aur checksum ko jod kar 1's complement nikalta hai. Agar result **0** aaye toh data sahi hai, warna error hai.

### **3. CRC (Cyclic Redundancy Check)**

* Yeh sabse powerful aur reliable error-detection technique hai, jo **Data Link Layer (Ethernet, HDLC)** mein use hoti hai.
* Yeh **Binary Division (Modulo-2 XOR Division)** par kaam karti hai.
* Sender aur Receiver dono ke paas pehle se ek common **Divisor (Generator Polynomial)** hota hai.

---

**• Detailed Explanation with Example: CRC (Cyclic Redundancy Check)**

**Working Steps:**

1. **Sender Side:**
* Agar Divisor $n$ bits ka hai, toh asli data ke end mein **$n - 1$ zeros (`0`s)** lagaye jate hain.
* Ab is naye data ko Divisor se **XOR division** kiya jata hai.
* Division ke baad jo **Remainder (CRC bits)** bachta hai, use un $n - 1$ zeros ki jagah replace karke receiver ko bhej diya jata hai.


2. **Receiver Side:**
* Receiver aaye hue poora data (**Data + CRC**) ko usi same Divisor se divide karta hai.
* Agar **Remainder = 0** aata hai -> **No Error** (Data Accept).
* Agar **Remainder $\neq$ 0** aata hai -> **Error Detected** (Data Reject).



**Numerical Example:**

* **Original Data:** `1101`
* **Divisor (Generator):** `1011` (4 bits, so $n = 4$)

**Step 1: Sender Side (Append $n-1 = 3$ zeros)**

* Data after adding 3 zeros = `1101000`
* Divide `1101000` by `1011` (using XOR: same bits = `0`, different bits = `1`):

```text
          1110  (Quotient)
        +---------
  1011  | 1101000
          1011
          ----
           1100
           1011
           ----
            1110
            1011
            ----
             1010
             1011
             ----
              001  <--- Remainder (CRC = 001)

```

* **Transmitted Data (Data + CRC):** `1101` + `001` = **`1101001`**

**Step 2: Receiver Side (Verify by dividing `1101001` by `1011`)**

```text
          1110
        +---------
  1011  | 1101001
          1011
          ----
           1100
           1011
           ----
            1110
            1011
            ----
             1011
             1011
             ----
              000  <--- Remainder is 0 (No Error!)

```

* Kyunki remainder `000` aaya hai, receiver confirm kar leta hai ki data bilkul sahi hai.

---

**• Conclusion**
Error-detection techniques network communication ki reliability badhati hain. **Parity Check** simple hai, **Checksum** upper layers mein use hota hai, aur **CRC** apni high accuracy ki wajah se Data Link Layer par burst errors pakadne ke liye sabse best maana jata hai.

    
5. **Ethernet and CSMA:** Explain CSMA protocols and Ethernet access methods/frame format.  
    **1 paper:** Apr–May 2025.
    **Q5. Ethernet and CSMA: Explain CSMA protocols and Ethernet access methods/frame format.**

---

**Ans.**

**• Introduction:**

* **Ethernet (IEEE 802.3)** Wired LAN (Local Area Network) ki sabse popular technology hai jo Data Link Layer aur Physical Layer par kaam karti hai.
* Jab ek hi shared cable (medium) se kai computers jude hote hain, toh agar do computers ek saath data bhej dein toh **Collision** (data takrana) ho jata hai.
* Collision rokne ke liye **CSMA (Carrier Sense Multiple Access)** protocols use kiye jate hain.

---

**• CSMA Protocols (Carrier Sense Multiple Access)**

* **Basic Rule ("Listen Before Talk"):** Data bhejne se pehle har device cable (medium) ko sunta (sense karta) hai ki line free (idle) hai ya busy.
* **CSMA ke 3 Persistence Methods:**
1. **1-Persistent CSMA:** Device lagatar line ko check karta rehta hai. Jaise hi line free hoti hai, woh **turant (100% probability ke saath)** data bhej deta hai. (Ismein collision ka chance thoda zyada rehta hai).
2. **Non-Persistent CSMA:** Agar line busy hai, toh device lagatar check karne ki jagah ek **random time** ke liye wait karta hai aur phir se check karta hai. (Collision kam hota hai, par delay badh jata hai).
3. **p-Persistent CSMA:** Line free hone par device **$p$ probability** ke saath data bhejta hai, aur $(1 - p)$ probability ke saath agle time slot tak wait karta hai.



---

**• Ethernet Access Method: CSMA/CD (Collision Detection)**

* Traditional Wired Ethernet **CSMA/CD (Carrier Sense Multiple Access with Collision Detection)** method use karta hai.
* *(Note: Wireless Wi-Fi mein **CSMA/CA — Collision Avoidance** use hota hai).*

**Working Steps of CSMA/CD:**

1. **Carrier Sense (Listen):** Device check karta hai ki channel idle (free) hai ya busy.
2. **Transmit Data:** Channel free milne par device data frame bhejna shuru karta hai aur saath-saath line ko monitor bhi karta rehta hai.
3. **Collision Detection:** Agar do devices ek hi samay par data bhej dein aur signal takra jaye (voltage level badh jaye), toh collision detect ho jata hai.
4. **Jam Signal & Backoff:** Collision hote hi device transmission rok kar ek **Jam Signal** bhejta hai taaki sabko pata chal jaye, aur phir **Binary Exponential Backoff** algorithm se ek random time wait karke dobara data bhejta hai.

---

**• Ethernet Frame Format (IEEE 802.3)**

Standard Ethernet frame mein **7 fields** hoti hain (Minimum frame size = **64 Bytes**, Maximum = **1518 Bytes**):

```text
+----------+-------+-------------+-------------+--------+-------------------+----------+
| Preamble |  SFD  | Destination |   Source    | Length |  Data & Padding   |   CRC    |
| (7 Bytes)| (1 B) | Address(6B) | Address(6B) | (2 B)  | (46 - 1500 Bytes) | (4 Bytes)|
+----------+-------+-------------+-------------+--------+-------------------+----------+

```

**Fields Explanation:**

1. **Preamble (7 Bytes):** Ismein `10101010` ka pattern hota hai jo sender aur receiver ki clocks ko **synchronize** karta hai.
2. **SFD (Start Frame Delimiter - 1 Byte):** Iski value `10101011` hoti hai. Last ke do `11` receiver ko batate hain ki ab asli frame shuru hone wala hai.
3. **Destination Address (6 Bytes):** Receiver device ka **48-bit MAC Address** hota hai.
4. **Source Address (6 Bytes):** Sender device ka **48-bit MAC Address** hota hai.
5. **Length / Type (2 Bytes):** Yeh batata hai ki aage Data field mein kitne bytes ka data hai (ya kaunsa upper-layer protocol jaise IPv4/IPv6 use ho raha hai).
6. **Data & Padding (46 to 1500 Bytes):**
* Ismein Network Layer se aaya hua asli IP packet hota hai.
* **Padding:** Minimum data size **46 bytes** hona zaroori hai (taaki collision detect ho sake). Agar data 46 bytes se kam ho, toh extra dummy bits (**Padding**) jod di jati hain.


7. **CRC (Cyclic Redundancy Check - 4 Bytes):** Receiver side par frame mein transmission errors check karne ke liye use hota hai.

---

**• Conclusion**
Ethernet aur CSMA/CD local area networks (LAN) ki neev hain. CSMA/CD shared cable par collisions ko smartly handle karta hai, jabki IEEE 802.3 frame format MAC addressing aur CRC error detection ke zariye fast aur reliable data delivery ensure karta hai.

### Unit III: Network Layer

1. ⭐ **Routing Algorithms:** Explain distance-vector and link-state routing, and compare them with examples.  
    **4 papers:** Nov–Dec 2021, Apr–May 2025, Nov–Dec 2025, Apr–May 2026.
       **Q1. Explain Distance Vector and Link State Routing and compare them.**

---

**Ans.**

**• Introduction**

* **Routing** ka matlab hai Source se Destination tak packet bhejne ke liye **best (lowest-cost) path** dhoondhna.
* Yeh kaam **Routing Algorithms** karte hain aur result ko **Routing Table** mein save karte hain.
* Iske **2 main algorithms** hain:
1. **Distance Vector Routing (DVR)**
2. **Link State Routing (LSR)**



---

**• Example Network:**

```text
        1           2           1
   (A) ------- (B) ------- (C) ------- (D)
    \                     /
     +--------- 5 -------+

```

*(Edges: A–B = 1, A–C = 5, B–C = 2, C–D = 1)*

---

### **(A) Distance Vector Routing (DVR)**

* Yeh **Bellman-Ford Algorithm** par kaam karta hai.
* Har router ko sirf apne **direct neighbors** ki jaankari hoti hai, poore network ka map nahi hota ("Routing by rumor").
* Har router apni **poori Routing Table** har thodi der mein (periodic, jaise har 30 sec) sirf apne direct neighbors ko bhejta hai.
* **Formula:** $D_x(y) = \min_v \{ c(x, v) + D_v(y) \}$

**1. Initial Table (Sirf Direct Neighbors ka Distance):**

| From \ To | A | B | C | D |
| --- | --- | --- | --- | --- |
| **A** | 0 | 1 | 5 | $\infty$ |
| **B** | 1 | 0 | 2 | $\infty$ |
| **C** | 5 | 2 | 0 | 1 |
| **D** | $\infty$ | $\infty$ | 1 | 0 |

**2. Final Table (Neighbors se table exchange karne ke baad Shortest Path):**

* *A se C ka naya path:* `A -> B -> C` = $1 + 2 = 3$ (5 se chhota hai, isliye update hoga).
* *A se D ka naya path:* `A -> B -> C -> D` = $1 + 2 + 1 = 4$.

| From \ To | A | B | C | D |
| --- | --- | --- | --- | --- |
| **A** | 0 | 1 | 3 | 4 |
| **B** | 1 | 0 | 2 | 3 |
| **C** | 3 | 2 | 0 | 1 |
| **D** | 4 | 3 | 1 | 0 |

---

### **(B) Link State Routing (LSR)**

* Yeh **Dijkstra's Shortest Path First (SPF) Algorithm** par kaam karta hai.
* Har router ke paas **poore network ka complete map (topology)** hota hai.
* Har router sirf apne direct links ki jaankari (**LSP - Link State Packet**) poore network ke sabhi routers ko bhejta hai (**Flooding** ke through), aur yeh updates sirf tab bheje jate hain jab network mein koi change aaye (**Event-triggered**).

**Dijkstra's Calculation (Source = A ke liye):**

* **Shortest Path Tree:** `(A) --1--> (B) --2--> (C) --1--> (D)`

| Step / Visited | A | B | C | D |
| --- | --- | --- | --- | --- |
| **Initial (A)** | **[0]** | 1 | 5 | $\infty$ |
| **Visit B (1)** | 0 | **[1]** | 3 *(1+2)* | $\infty$ |
| **Visit C (3)** | 0 | 1 | **[3]** | 4 *(3+1)* |
| **Visit D (4)** | 0 | 1 | 3 | **[4]** |

---

### **(C) Comparison: DVR vs LSR**

| Feature | Distance Vector Routing (DVR) | Link State Routing (LSR) |
| --- | --- | --- |
| **Network Knowledge** | Sirf **direct neighbors** ki knowledge hoti hai. | **Poore network** ka complete map hota hai. |
| **Info Shared** | **Poori Routing Table** share karta hai. | Sirf apne **direct neighbors ki info (LSP)** share karta hai. |
| **Recipient** | Sirf apne **direct neighbors** ko bhejta hai. | Network ke **sabhi routers** ko bhejta hai (**Flooding**). |
| **Update Frequency** | Har thodi der mein (**Periodic**, jaise 30 sec). | Jab network mein koi **change** ho (**Event-triggered**). |
| **Algorithm Used** | **Bellman-Ford** Algorithm. | **Dijkstra's** Algorithm. |
| **Convergence Speed** | Slow (Count-to-Infinity problem ho sakti hai). | Fast (Loops nahi bante). |
| **Example** | **RIP** (Routing Information Protocol). | **OSPF** (Open Shortest Path First).

 |

---

**• Conclusion**
**DVR** simple hai aur chhote networks ke liye theek hai, lekin slow convergence ki wajah se bade networks mein dikkat karta hai. **LSR** thoda complex zaroor hai par fast aur loop-free hone ki wajah se bade aur modern networks (jaise OSPF) mein sabse zyada use hota hai.

    
2. ⭐ **IPv4 and IPv6:** Compare IPv4 and IPv6; explain the main improvements in IPv6.  
    **3 papers:** Nov–Dec 2021, Nov–Dec 2025, Apr–May 2026.
---

**Ans.**

### **(a) Introduction**

* **IP (Internet Protocol):** Network Layer (NL) ka main protocol hai jo connectionless aur unreliable (best-effort) datagram service deta hai.
* **IPv4:** Yeh 32-bit address use karta hai, jisse lagbhag $2^{32}$ (~4.3 billion) unique addresses bante hain.
* **IPv6:** Yeh 128-bit address use karta hai, jisse $2^{128}$ (~340 trillion trillion / undecillion) unique addresses bante hain.



---

### **(b) Comparison Table ->**

| Feature | IPv4 | IPv6 |
| --- | --- | --- |
| **Address Length** | **32-bit** (4 bytes) | **128-bit** (16 bytes) |
| **Format / Notation** | Dotted Decimal (e.g., `192.168.1.1`) | Hexadecimal Colon-separated (e.g., `2001:0db8::1`) |
| **Example** | `172.16.254.1` | `2001:db8:3333:4444:5555:6666:7777:8888` |
| **Number of Addresses** | $2^{32}$ (~4.3 Billion) | $2^{128}$ (~340 Undecillion) |
| **Configuration** | Manual ya DHCP ke through | Auto-configuration (SLAAC) aur DHCPv6 |
| **Security (IPsec)** | Optional (baad mein add kiya gaya) | **Built-in / Mandatory** (IPsec default hota hai) |
| **Header Size** | Variable (**20 to 60 bytes**) | Fixed (**40 bytes**) |
| **Packet Fragmentation** | Sender aur Routers dono karte hain | Sirf **Sender** karta hai (Routers nahi karte)

 |

---

### **(c) Main Improvements in IPv6**

* **Bigger Address Space:**
* IPv4 ke 4.3 billion addresses khatam hone lage the. IPv6 128-bit addresses deta hai jisse duniya ke har device (mobiles, IoT, sensors) ko apna unique public IP mil sakta hai aur NAT ki zaroorat khatam ho jati hai.


* **Built-in Security (IPsec):**
* IPv6 mein **IPsec (Internet Protocol Security)** default built-in hota hai, jo data ko encryption aur authentication dekar communication ko zyada safe banata hai.


* **Faster & Simple Header:**
* IPv6 ka header **40 bytes fixed** hota hai aur ismein kam fields hoti hain (checksum field hata di gayi hai), jisse routers packets ko bahut tez process aur forward karte hain.


* **Plug and Play (Auto-configuration):**
* IPv6 mein **SLAAC (Stateless Address Autoconfiguration)** hota hai, jisse device network se connect hote hi bina kisi DHCP server ya manual setup ke khud apna IP address bana leta hai.


* **Better Routing & No Router Fragmentation:**
* Hierarchical addressing ki wajah se routing tables chhoti rehti hain. Saath hi routers packet ko fragment (todte) nahi hain, jisse packet forwarding aur fast ho jati hai.


* **Better QoS (Quality of Service):**
* IPv6 header mein **Flow Label** field hoti hai jo real-time traffic (jaise video streaming, voice calls) ko pehchan kar unhe high priority aur smooth delivery deti hai.





---

**• Conclusion**
IPv6 ko IPv4 ki limitations (khaas kar IP addresses ki kami aur security) ko door karne ke liye banaya gaya hai. Apne huge address space, built-in security, aur fast routing ki wajah se IPv6 modern Internet aur IoT ka future hai.
    
3. ⭐ **OSPF:** Explain OSPF operation or write a short note on OSPF.  
    **3 papers:** Nov–Dec 2021, Apr–May 2025, Apr–May 2026.
  **Q3. OSPF: Explain OSPF operation or write a short note on OSPF.**

---

**Ans.**

**• Introduction**

* **OSPF (Open Shortest Path First)** ek popular **Link-State Routing Protocol** hai.
* Yeh ek **Interior Gateway Protocol (IGP)** hai, matlab ek hi organization ya Autonomous System (AS) ke andar best path dhoondhne ke liye use hota hai.
* Yeh **Dijkstra’s Shortest Path First (SPF) Algorithm** par kaam karta hai aur **Cost (Bandwidth)** ko metric ki tarah use karta hai (jitni zyada speed/bandwidth, utni kam cost).
* Yeh **IP Protocol Number 89** par kaam karta hai.

---

**• OSPF Areas (Hierarchical Structure)**

* Bade networks ko manage karne ke liye OSPF poore network ko chhote **Areas** mein baant deta hai:
* **Area 0 (Backbone Area):** Yeh main central area hai jisse baaki saare areas jude rehte hain.
* **Regular Areas (Area 1, Area 2...):** Yeh local networks hote hain jo Area 0 ke through aapas mein baat karte hain.



**Diagram:**

```text
      +--------------+          +--------------+          +--------------+
      |    Area 1    |          |    Area 0    |          |    Area 2    |
      | (Regular)    |---[ABR]--|  (Backbone)  |--[ABR]---| (Regular)    |
      +--------------+          +--------------+          +--------------+
      *(ABR = Area Border Router)*

```

---

**• OSPF Operation (Working Step-by-Step)**

OSPF **5 simple steps** mein kaam karta hai:

1. **Neighbor Discovery (Hello Packet):**
* Sabse pehle har router apne aas-paas ke routers ko **Hello Packet** bhejta hai (har 10 second mein) taaki pata chale ki kaun-kaun se neighbors active hain.


2. **Adjacency Banana (Database Sync):**
* Jab do routers ek doosre ko pehchan lete hain, toh woh **Adjacency** banate hain aur apni link-state information exchange karne ke liye ready ho jate hain.


3. **LSA Flooding (Link State Advertisement):**
* Har router apne direct links ki details (IP, cost, status) ek packet mein daalta hai jise **LSA** kehte hain.
* Yeh LSA poore area ke sabhi routers ko bheja jata hai (**Flooding**).


4. **LSDB Banana (Link State Database):**
* Sabhi routers se LSA milne ke baad, har router apne paas ek complete database (**LSDB**) bana leta hai. Ismein **poore network ka complete map** hota hai.


5. **Shortest Path Calculate Karna (Dijkstra's Algo):**
* Ab har router apne LSDB (network map) par **Dijkstra's Algorithm** chalata hai, sabse kam cost wala rasta nikalta hai, aur use apni **Routing Table** mein save kar leta hai.



---

**• OSPF Packet Types (5 Main Packets)**

1. **Hello:** Neighbors dhoondhne aur unhe zinda (alive) rakhne ke liye.
2. **DBD (Database Description):** Short summary bhej kar check karne ke liye ki kiske paas kya info hai.
3. **LSR (Link State Request):** Missing link details mangne ke liye.
4. **LSU (Link State Update):** Asli LSA packets (updates) bhejne ke liye.
5. **LSAck (Link State Acknowledgement):** Update milne ki confirmation dene ke liye.

---

**• Advantages of OSPF**

* **Fast Convergence:** Network mein koi link tootne par bahut jaldi naya rasta dhoondh leta hai.
* **Loop-Free:** Poore network ka map hone ki wajah se routing loops nahi bante.
* **No Hop Limit:** RIP mein sirf 15 hops ki limit thi, OSPF mein koi limit nahi hai (bade networks ke liye best).
* **Bandwidth Based:** Yeh sirf hops (routers) nahi ginta, balki fast link (high bandwidth) ko priority deta hai.

---

**• Conclusion**
OSPF aaj ke time ka sabse reliable aur fast routing protocol hai. Yeh **Hello packets**, **LSA flooding**, aur **Dijkstra's algorithm** ka use karke bade networks mein bina loop ke sabse best rasta dhoondhta hai.
    
4. **ICMP:** Draw and explain the ICMP message format, or write a short note on ICMP.  
    **2 papers:** Nov–Dec 2021, Nov–Dec 2025.
    **Q4. ICMP: Draw and explain the ICMP message format, or write a short note on ICMP.**

---

**Ans.**

**• Introduction**

* **ICMP (Internet Control Message Protocol)** Network Layer (Layer 3) ka ek supporting protocol hai.
* Kyunki **IP (Internet Protocol)** unreliable hota hai aur usmein error reporting ka koi system nahi hota, isliye **ICMP** ka use network mein hone wale **errors ko report karne** aur **network diagnostics (testing)** ke liye kiya jata hai.
* Yeh IP datagram ke andar encapsulate hokar travel karta hai (**IP Protocol Number 1**).
* **Famous Tools:** `PING` aur `TRACEROUTE` ICMP protocol ka hi use karte hain.

---

**• ICMP Message Format (Header = 8 Bytes)**

Har ICMP message ka header **8 bytes** ka hota hai, aur uske neeche data section hota hai:

```text
  0                   1                   2                   3
  0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
 +---------------+---------------+-------------------------------+
 |  Type (8 bit) |  Code (8 bit) |       Checksum (16 bit)       |
 +---------------+---------------+-------------------------------+
 |                Rest of the Header (32 bits)                   |
 |        (Depends on Type & Code — e.g., Identifier, Seq No.)   |
 +---------------------------------------------------------------+
 |                 Data Section (Variable Length)                |
 |         (Error info ya Ping ka test data hota hai)            |
 +---------------------------------------------------------------+

```

**Fields Explanation:**

1. **Type (8 bits):** Yeh batata hai ki ICMP message kis category ka hai (Jaise: Echo Request, Echo Reply, Destination Unreachable).
2. **Code (8 bits):** Yeh us specific Type ka sub-type ya exact reason batata hai (Jaise: Network unreachable hai ya Host unreachable).
3. **Checksum (16 bits):** Yeh poore ICMP message (header + data) mein error check karne ke liye use hota hai.
4. **Rest of the Header (32 bits):** Is field ka use Type aur Code ke hisaab se badalta rehta hai (Jaise `Ping` mein ismein Identifier aur Sequence Number hota hai).
5. **Data Section:**
* **Error messages** mein iske andar us original IP packet ka header + pehle 8 bytes hote hain jiski wajah se error aaya tha.
* **Query messages** mein iske andar testing data hota hai.



---

**• Types of ICMP Messages (2 Main Categories)**

1. **Error-Reporting Messages:**
Jab kisi packet ko deliver karne mein router ya host ko koi problem aati hai, toh woh sender ko yeh messages bhejta hai:
* **Destination Unreachable (Type 3):** Jab packet destination tak nahi pahunch pata (e.g., network down ho).
* **Source Quench (Type 4):** Jab network mein congestion ho jaye aur sender ko speed kam karne ko kaha jaye.
* **Time Exceeded (Type 11):** Jab packet ka **TTL (Time-To-Live)** zero ho jaye (routing loop se bachne ke liye).
* **Redirect (Type 5):** Jab router sender ko koi better/shorter path batata hai.


2. **Query Messages (Request & Reply):**
Yeh network check aur troubleshoot karne ke liye pair mein aate hain:
* **Echo Request (Type 8) & Echo Reply (Type 0):** Yeh check karne ke liye ki koi server ya computer active (online) hai ya nahi (`PING` command).
* **Timestamp Request (Type 13) & Reply (Type 14):** Do devices ke beech packet aane-jane ka time (RTT) aur clock sync check karne ke liye.



---

**• Conclusion**
ICMP internet ka "feedback aur diagnostic system" hai. Yeh IP ki kami ko poora karta hai aur network admins ko `Ping` aur `Traceroute` jaise tools ke zariye network errors aur connectivity check karne mein madad karta hai.
5. **Network Layer Functions:** Explain the main duties of the network layer.  
    **2 papers:** Nov–Dec 2021, Apr–May 2026.

---

**Ans.**

**• Introduction**

* **Network Layer** OSI model ki **3rd layer** hai.
* Yeh **Host-to-Host (Source-to-Destination) delivery** ke liye responsible hoti hai, matlab data packets ko ek computer se doosre computer tak poore internet (multiple networks) ke through pahunchati hai.
* Is layer ka main protocol **IP (Internet Protocol)** hai aur main device **Router** hota hai.

---

**• Diagram (Host-to-Host Delivery):**

```text
   Source Host                                         Destination Host
  +-----------+                                         +-----------+
  |Application|                                         |Application|
  +-----------+                                         +-----------+
  | Transport |                                         | Transport |
  +-----------+       [ Router 1 ]   [ Router 2 ]       +-----------+
  |  Network  | -----> | Network | -> | Network | ----> |  Network  |
  +-----------+        +---------+    +---------+       +-----------+
  | Data Link |        |Data Link|    |Data Link|       | Data Link |
  +-----------+        +---------+    +---------+       +-----------+
  | Physical  | -----> |Physical | -> |Physical | ----> | Physical  |
  +-----------+        +---------+    +---------+       +-----------+

```

---

**• Main Duties**

1. **Logical Addressing (IP Dena):**
* Internet par har device ko uniquely pehchanne ke liye Network layer ek **Logical Address (IP Address)** deti hai.
* Data Link layer ka MAC address sirf local network (LAN) mein kaam karta hai, jabki IP address poore world mein device ka pata batata hai.


2. **Routing:**
* Source se Destination tak pahunchne ke bahut saare raste (paths) hote hain.
* **Routing** ka matlab hai in sabhi raston mein se **sabse best (shortest / lowest-cost) path** choose karna. Yeh kaam routing algorithms (RIP, OSPF) karte hain.


3. **Packetizing:**
* Sender side par Transport layer se aane wale data (Segment) par **Source IP** aur **Destination IP** ka header lagakar ek **IP Packet (Datagram)** banana **Packetizing** kehlata hai.
* Receiver side par yeh header hata kar original data upar bhej diya jata hai.


4. **Forwarding:**
* Jab kisi Router ke paas koi packet aata hai, toh router uska Destination IP dekh kar apni **Routing Table** check karta hai aur packet ko sahi output port (agle router) par aage bhej deta hai. Ise **Forwarding** kehte hain.


5. **Fragmentation (and Reassembly):**
* Har network ki apni ek maximum packet size limit hoti hai jise **MTU (Maximum Transmission Unit)** kehte hain.
* Agar IP packet ka size network ki limit se bada hota hai, toh Network layer use chhote-chhote pieces (**Fragments**) mein tod deti hai, aur destination par wapas jod deti hai.


6. **Internetworking:**
* Alag-alag tarah ke networks (jaise Wi-Fi, Ethernet, 4G/5G) ko aapas mein jod kar ek single bada network (Internet) banana taaki data unke beech smoothly transfer ho sake.



> **Trick (Yaad rakhne ke liye):**
> * **Data Link Layer ->** Ek hi network (**LAN**) mein delivery (MAC Address se).
> * **Network Layer ->** Poore **World (Internet)** mein network-to-network delivery (IP Address se).
> 
> 

---

**• Conclusion**
Network Layer internet communication ki backbone hai. Yeh IP addressing, routing, aur packet forwarding ke zariye ensure karti hai ki data duniya ke kisi bhi kone mein sahi destination computer tak pahunch jaye.

### Unit IV: Transport Layer

1. ⭐ **TCP and UDP:** Differentiate TCP and UDP, with their features and applications.  
    **3 papers:** Nov–Dec 2021, Apr–May 2025, Nov–Dec 2025.
     **Q1. Differentiate TCP and UDP with their features and applications.**

---

**Ans.**

**• Introduction:**

* **Transport Layer** ke do main protocols hain: **TCP** aur **UDP**.


* Dono **Process-to-Process delivery** karte hain, lekin working style alag hoti hai:
* **TCP (Transmission Control Protocol):** Reliable aur connection-oriented protocol hai.


* **UDP (User Datagram Protocol):** Fast aur connectionless protocol hai.





---

**• TCP - Features**

* **Connection-Oriented:** Data bhejne se pehle 3-way handshake (SYN, SYN-ACK, ACK) se connection banata hai.
* **Reliable Delivery:** Acknowledgement (ACK) aur Retransmission ka use karke guarantee deta hai ki data bina loss ke pahunchega.
* **Ordered Data:** Sequence numbers ki madad se data ko sahi sequence mein deliver karta hai.
* **Flow & Congestion Control:** Receiver ke buffer aur network traffic ke hisaab se speed control karta hai.
* **Heavy Header (20 to 60 bytes):** Zyada control fields hone ki wajah se iska header bada hota hai.

**TCP Header Format (20-60 Bytes):**

```text
+----------------------------------+----------------------------------+
|      Source Port (16 bits)       |    Destination Port (16 bits)    |
+----------------------------------+----------------------------------+
|                        Sequence Number (32)                         |
+---------------------------------------------------------------------+
|                    Acknowledgment Number (32)                       |
+---------------+---------+--------+----------------------------------+
| HLEN | Resv.  |U|A|P|R|S|F|  |        Window Size (16 bits)         |
| (4)  |  (6)   |R|C|S|S|Y|I|  |                                      |
|      |        |G|K|H|T|N|N|  |                                      |
+---------------+---------+--------+----------------------------------+
|         Checksum (16)            |       Urgent Pointer (16)        |
+----------------------------------+----------------------------------+
|                    Options + Padding (0 - 40 bytes)                 |
+---------------------------------------------------------------------+

```



---

**• UDP - Features**

* **Connectionless:** Bina koi connection banaye seedha data packets (datagrams) bhej deta hai.
* **Unreliable:** Packet pahuncha ya lost hua, iski koi guarantee ya acknowledgement nahi hoti.
* **Very Fast (Low Latency):** Handshake aur extra checks na hone ki wajah se bahut tez kaam karta hai.
* **No Flow / Congestion Control:** Apni full speed se data bhejta rehta hai.
* **Lightweight Header (Fixed 8 bytes):** Bahut chhota header hota hai, jisse overhead kam rehta hai.

**UDP Header Format (8 Bytes):**

```text
+----------------------------------+----------------------------------+
|      Source Port (16 bits)       |    Destination Port (16 bits)    |
+----------------------------------+----------------------------------+
|         Length (16 bits)         |        Checksum (16 bits)        |
+----------------------------------+----------------------------------+
|                    Data (Application Message)                       |
+---------------------------------------------------------------------+

```



---

**• Difference Table**

| Feature | TCP | UDP |
| --- | --- | --- |
| **Full Form** | Transmission Control Protocol | User Datagram Protocol |
| **Connection** | Connection-oriented | Connectionless |
| **Reliability** | Reliable (ACK & Retransmission) | Unreliable (No ACK) |
| **Speed** | Slow (due to checks & handshake) | Very Fast |
| **Header Size** | 20 to 60 bytes | Fixed 8 bytes |
| **Data Ordering** | Maintains sequence order | No sequence order |
| **Flow / Congestion Control** | Yes | No |

---

**• Applications**

* **TCP Applications (Jahan 100% accuracy zaroori ho):**
* Web Browsing (**HTTP / HTTPS**)
* Email (**SMTP, IMAP, POP3**)
* File Transfer (**FTP**)


* **UDP Applications (Jahan speed aur real-time response zaroori ho):**
* Live Video Streaming & Video Calls (Zoom, YouTube Live)
* Online Multiplayer Gaming
* **DNS** (Domain Name System) aur **DHCP**



---

**• Conclusion**
TCP aur UDP dono apni jagah best hain: jahan data loss bilkul nahi chalega (jaise banking, file download) wahan **TCP** use hota hai, aur jahan thoda packet loss chalega par speed sabse zaroori hai (jaise live streaming, gaming) wahan **UDP** use hota hai.
        
    
2. ⭐ **Congestion Control:** What is congestion? Explain how TCP handles congestion.  
    **3 papers:** Nov–Dec 2021, Apr–May 2025, Nov–Dec 2025.
        **Q2. What is Congestion? Explain how TCP handles Congestion.**

---

**Ans.**

**• What is Congestion**

* Jab network mein data packets ki sankhya uski capacity se zyada ho jati hai, toh network slow ho jata hai — is situation ko **Congestion** kehte hain.
* **Causes:**
* Router buffer (memory) ka full ho jana.
* Slow processors ya low bandwidth links.


* **Effects:**
* **Packet Loss:** Buffer full hone par routers naye packets drop karne lagte hain.
* **High Delay:** Packets ko queue mein zyada der wait karna padta hai.
* **Low Throughput:** Actual data transfer rate gir jata hai.



**• Graphs (Throughput vs Load & Delay vs Load):**

```text
  Throughput ^        / (Capacity)           Delay ^                /
             |       / \                           |               /
             |      /   \                          |              /
             |     /     \                         |             /
             +----/-------\----->                  +------------/------>
                      Load                                 Load

```

**• Open Loop vs Closed Loop Congestion Control**

* **Open Loop (Prevention):** Congestion hone se **pehle** hi use rokne ki koshish karta hai (Jaise: Retransmission policy, Window policy, Admission control).
* **Closed Loop (Removal):** Congestion hone ke **baad** use detect karke khatam karta hai (Jaise: Backpressure, Choke packet, Implicit/Explicit signaling).

**• TCP Congestion Control**
TCP congestion ko control karne ke liye **Congestion Window (`cwnd`)** ka size adjust karta hai. Iske **3 main phases** hote hain (AIMD - Additive Increase Multiplicative Decrease):

```text
  cwnd ^               Timeout (cwnd = 1)
       |                  /\          3 Duplicate ACKs
       |                 /  \             /\  <-- Fast Recovery
       |   ssthresh=16  /    \           /  \
       |      -------->/      \         /    \---- (Congestion Avoidance: +1/RTT)
       |     / (Congestion     \       /
       |    /   Avoidance)      \     /
       |   /                     \   /
       |  / (Slow Start:          \ /  <-- ssthresh = cwnd/2
       | /   Double/RTT)           V
       +------------------------------------------------> Time (RTT)

```

1. **Slow Start (Exponential Growth):**
* Shuru mein `cwnd = 1 MSS` hota hai.
* Har RTT (Round Trip Time) ke baad `cwnd` **double** (1, 2, 4, 8, 16...) hota jata hai jab tak woh `ssthresh` (Slow Start Threshold) tak nahi pahunch jata.


2. **Congestion Avoidance (Linear Growth):**
* Jab `cwnd` threshold (`ssthresh`) par pahunch jata hai, toh speed slow kar di jati hai.
* Ab har RTT mein `cwnd` sirf **+1 MSS** (linearly) badhta hai taaki congestion na ho.


3. **Congestion Detection & Fast Recovery:**
* **Case 1 (Timeout):** Agar packet loss ki wajah se **Timeout** hota hai (severe congestion), toh `ssthresh` ko half (`cwnd / 2`) kar diya jata hai aur `cwnd` wapas **1** par aa kar phir se **Slow Start** shuru hota hai.
* **Case 2 (3 Duplicate ACKs):** Agar **3 Duplicate ACKs** milte hain (mild congestion), toh `ssthresh = cwnd / 2` set hota hai aur `cwnd` 1 par jane ki jagah seedha `ssthresh` se **Fast Recovery** (Congestion Avoidance) shuru karta hai.





**• Conclusion**
Congestion network ki performance (throughput aur delay) ko kharab karta hai. TCP apne **Slow Start, Congestion Avoidance,** aur **Fast Recovery** phases ke through traffic speed ko smartly control karta hai taaki network stable aur fast rahe.

    
3. ⭐ **Transport Layer Services:** Explain the duties or services of the transport layer.  
    **3 papers:** Nov–Dec 2021, Apr–May 2025, Apr–May 2026.
       **Q3. Explain the duties / services of the Transport Layer.**

---

**Ans.**

**• Introduction**

* **Transport Layer** OSI model ki **4th layer** hai jo Network Layer (host-to-host delivery) aur Application Layer ke beech bridge ka kaam karti hai.
* Yeh **Process-to-Process delivery** provide karti hai, matlab data ko ek computer ke specific program (app) se doosre computer ke specific program tak pahunchati hai.
* Is layer ke do main protocols hain: **TCP** (Reliable) aur **UDP** (Fast/Unreliable).

**• Transport Layer: Process-to-Process Delivery (Diagram)**

```text
      Host A (Client)                                     Host B (Server)
+-------------------------+                         +-------------------------+
| [Browser]   [Mail App]  |                         | [Web Server] [SMTP Srv] |
+-------------------------+                         +-------------------------+
|  Transport (TCP / UDP)  | <--- TCP/UDP (Port) --->|  Transport (TCP / UDP)  |
|                         |   (Process-to-Process)  |                         |
+-------------------------+                         +-------------------------+
|      Network (IP)       | <--- IP (IP Address) -->|      Network (IP)       |
|                         |     (Host-to-Host)      |                         |
+-------------------------+                         +-------------------------+
|    Data Link + Phy      |                         |    Data Link + Phy      |
+-------------------------+                         +-------------------------+
             |                                                   |
             +-------------------- Internet ---------------------+

```

**• Services / Duties (Trick: PAMS CERFQ)**

1. **Process-to-Process Delivery:**
* Network layer sirf data ko ek computer (Host) se doosre computer tak pahunchati hai. Transport layer use sahi application (Process) tak deliver karti hai.


2. **Addressing (Port Number):**
* Ek computer par ek saath kai apps (Browser, Gmail, Spotify) chalti hain. Sahi app ko pehchanne ke liye Transport layer **16-bit Port Number** (0 to 65535) use karti hai.


3. **Multiplexing & Demultiplexing:**
* **Multiplexing (Sender Side):** Alag-alag apps (`P1, P2, P3`) se data lekar unpar port numbers add karna aur ek single Network layer (IP) ko bhejna.
* **Demultiplexing (Receiver Side):** Network layer se data lekar port numbers dekh kar wapas sahi apps (`P1, P2, P3`) ko distribute karna.


```text
Sender (Multiplexing)                         Receiver (Demultiplexing)
 [P1]  [P2]  [P3]                                [P1]  [P2]  [P3]
   \    |    /                                     ^    ^    ^
    v   v   v                                      |    |    |
[Transport (Mux)] --->[ IP ]===(Segment)===>[ IP ]--->[Transport (Demux)]
                               (Port No.)

```


4. **Segmentation & Reassembly:**
* **Segmentation:** Sender side par bade message ko chhote-chhote pieces (**Segments**) mein todna aur har segment par sequence number lagana.
* **Reassembly:** Receiver side par sequence number ke hisaab se sabhi segments ko wapas jod kar original message banana.


5. **Connection Control:**
* Transport layer do tarah ki service de sakti hai:
* **Connection-Oriented (TCP):** Data bhejne se pehle connection banata hai (3-way handshake), phir data bhejta hai, aur phir connection close karta hai.
* **Connectionless (UDP):** Bina connection banaye seedha data packets bhej deta hai.




6. **Reliability / Error Control:**
* Data transfer ke dauran agar koi segment lost, corrupt, ya duplicate ho jaye, toh Transport layer (TCP) **Checksum, Acknowledgement (ACK),** aur **Retransmission** ka use karke use theek karti hai.


7. **Flow Control:**
* Yeh ensure karta hai ki fast sender slow receiver ko zyada data bhej kar overwhelm (buffer overflow) na kare. Iske liye **Sliding Window Protocol** use hota hai.


8. **Quality of Service (QoS):**
* Yeh application ki zaroorat ke hisaab se reliability, low delay, aur proper bandwidth manage karne mein madad karti hai (jaise video call ke liye fast UDP aur file download ke liye reliable TCP).





**• Conclusion**
Transport layer network communication ka core hai kyunki yeh raw host-to-host delivery ko ek reliable, error-free, aur process-to-process communication mein badalti hai.

    
4. ⭐ **Integrated and Differentiated Services:** Explain IntServ and DiffServ, and compare them.  
    **3 papers:** Apr–May 2025, Nov–Dec 2025, Apr–May 2026.
    **Q4. Explain Integrated Services and Differentiated Services and compare them.**

---

**Ans.**

**• Introduction**

* Normal Internet **Best-Effort Service** par kaam karta hai, jisme 100% delivery ya speed ki koi guarantee nahi hoti.
* Lekin real-time applications (jaise Video Call, VoIP, Live Streaming) ko **QoS (Quality of Service)** chahiye hota hai — jaise low delay, kam jitter, kam packet loss, aur fixed bandwidth.
* QoS dene ke liye IETF ne **2 Models** banaye:
1. **IntServ** (Integrated Services)
2. **DiffServ** (Differentiated Services)



---

**• Integrated Services (IntServ)**

* IntServ ek **flow-based** QoS model hai jisme har individual data flow (jaise ek video call) ke liye network mein **pehle se resources (bandwidth, buffer) reserve** kiye jate hain.
* Ismein resources reserve karne ke liye **RSVP (Resource Reservation Protocol)** use hota hai.
* **Working:**
1. **Path Message (Sender -> Receiver):** Sender ek `Path` message bhejta hai jisme **Tspec** (Traffic Specification — kitna traffic aayega) ki details hoti hain.
2. **RESV Message (Receiver -> Sender):** Receiver wapas `RESV` message bhejta hai jisme **Rspec** (Request Specification — kitni bandwidth/buffer chahiye) hota hai, jisse raste ke saare routers resources lock kar lete hain.



**Diagram:**

```text
           Path Message (Sender -> Receiver) [Tspec: traffic details]
          ------------------------------------------------------------->
  [Sender] ---------> [ Router 1 ] ---------> [ Router 2 ] ---------> [Receiver]
          <-------------------------------------------------------------
           RESV Message (Receiver -> Sender) [Rspec: bandwidth/buffer]

```

* **Limitation:** Har flow ka record rakhne ki wajah se bade networks (Internet) mein routers par load bahut badh jata hai (**Scalability Problem**).

---

**• Differentiated Services (DiffServ)**

* IntServ ki scalability problem ko solve karne ke liye **DiffServ** banaya gaya.
* Yeh ek **class-based** QoS model hai. Ismein pehle se reservation nahi hoti, balki packets ko alag-alag **priority classes** mein baant diya jata hai.
* IP packet ke header mein **DSCP (Differentiated Services Code Point)** field (6 bits) par ek priority tag laga diya jata hai.

**Diagram:**

```text
                      +---------------- DS Domain (ISP) ----------------+
                      |                                                 |
  [Host] ----------> [ Edge Router ] -----> [ Core Router ] -----> [ Edge Router ] ---> [Next Domain]
                      (Packet Classify       (Fast Forward          (Re-marking /
                       & DSCP Mark)           by Priority)           Shaping)

```

* **Working:**
* **Edge Router:** Network ke entry point par packets ko check (classify) karta hai aur unpar priority tag (**DSCP mark**) lagata hai (jaise Video Call ko High Priority, Email ko Normal Priority).
* **Core Router:** Beech ke routers sirf DSCP tag dekh kar packets ko forward karte hain (High priority wale pehle jate hain), isliye kaam bahut fast aur scalable hota hai.



---

**• Comparison (IntServ vs DiffServ)**

| Feature | Integrated Services (IntServ) | Differentiated Services (DiffServ) |
| --- | --- | --- |
| **Approach** | **Flow-based** (Har ek user/call ke liye alag). | **Class-based** (Traffic ko groups/classes mein baant kar). |
| **Reservation** | Data bhejne se pehle resource reserve hota hai (**RSVP** se). | Koi prior reservation nahi hoti. |
| **Router State** | Routers ko har flow ki info store karni padti hai (**Stateful**). | Core routers ko koi flow info store nahi karni padti (**Stateless**). |
| **Scalability** | **Low** (Bade networks ke liye suitable nahi). | **High** (Bade ISP aur Internet ke liye best). |
| **QoS Guarantee** | **Strict / Hard QoS** (100% guaranteed bandwidth). | **Soft QoS** (Priority ke hisaab se best service). |
| **Complexity** | High (Complex setup aur zyada overhead). | Low (Simple aur fast processing). |

---

**• Conclusion**
**IntServ** chhote networks mein strict QoS guarantee dene ke liye achha hai, lekin scalability issue ki wajah se bade networks mein fail ho jata hai. Isliye aaj ke modern Internet aur ISPs mein **DiffServ** ka use hota hai kyunki yeh simple, fast, aur highly scalable hai.
    
5. **TCP Connection Establishment:** Explain the TCP three-way handshake with a diagram.  
    **1 paper:** Apr–May 2025.
    **Q5. Explain the TCP Three-Way Handshake with Diagram.**

---

**Ans.**

**• Introduction**

* **TCP (Transmission Control Protocol)** ek connection-oriented aur reliable protocol hai.


* Actual data transfer shuru karne se pehle, Client aur Server ke beech ek secure connection establish hota hai, jise **TCP Three-Way Handshake** kehte hain.


* Ismein **3 messages (SYN, SYN+ACK, ACK)** exchange hote hain taaki dono sides ek doosre ki readiness aur initial sequence numbers ko confirm kar sakein.



---

**• Diagram**

```text
   Client (Active Open)                     Server (Passive Open)
          |                                           |
          |  1. SYN (Seq = x) [Req]                   |
          | ----------------------------------------> |  1 RTT (Connection
          |                                           |         Time)
          |  2. SYN + ACK (Seq = y, Ack = x+1)        |
          | <---------------------------------------- |
          |                                           |
          |  3. ACK (Ack = y+1)                       |
          | ----------------------------------------> |
          |       (Connection Established)            |
          |                                           |
          | <======== Data Transfer Starts =========> |

```

---

**• Steps**

1. **Step 1: SYN (Synchronize)**
* Client server se connection banane ke liye **Active Open** karta hai aur ek **SYN** packet bhejta hai.
* Ismein Client apna ek random Initial Sequence Number (`Seq = x`) bhejta hai taaki server ko pata chale ki data kis number se start hoga.


2. **Step 2: SYN + ACK (Synchronize + Acknowledge)**
* Server pehle se **Passive Open** (listening mode) mein hota hai.
* Client ki request milne par Server **SYN + ACK** packet wapas bhejta hai:
* **ACK (`Ack = x + 1`):** Yeh confirm karta hai ki client ka `SYN` mil gaya hai.
* **SYN (`Seq = y`):** Server apna khud ka Initial Sequence Number (`y`) client ko bhejta hai.




3. **Step 3: ACK (Acknowledge)**
* Client ko Server ka `SYN + ACK` milne par Client ek final **ACK** (`Ack = y + 1`) packet server ko bhejta hai.
* Iske baad **Connection Established** ho jata hai aur dono taraf se actual data transfer shuru ho jata hai.





---

**• Why 3-Way? (2-Way kyu nahi?)**

* **Full-Duplex Communication:** TCP mein data dono taraf (Client -> Server aur Server -> Client) se jata hai, isliye dono side ke sequence numbers (`x` aur `y`) ko confirm karne ke liye 3 steps zaroori hain.
* **Old Duplicate Packets se Bachav:** Agar network delay ki wajah se koi purana `SYN` packet server tak pahunch jaye, toh 2-way handshake mein server bina check kiye connection khol dega (resources waste honge). 3-way handshake mein Client 3rd step (`ACK`) nahi bhejega, jisse server samajh jayega ki yeh fake/purani request hai.

---

**• Conclusion**
TCP Three-Way Handshake ek reliable connection banane ka sabse zaroori step hai. Yeh ensure karta hai ki Client aur Server dono data bhejne aur receive karne ke liye ready hain, jisse communication bina data loss ke hota hai.

### Unit V: Application Layer and Security

1. ⭐ **Email Protocols:** Explain email working/architecture and the role of SMTP. Prepare IMAP and MIME as related short notes.  
    **4 papers:** Nov–Dec 2021, Apr–May 2025, Nov–Dec 2025, Apr–May 2026.
     **Q1. Email Protocols: Explain Email Working/Architecture and the role of SMTP, IMAP, and MIME.**

---

**Sol.**

**• Intro**

* Electronic Mail (Email) internet ki popular application hai.
* Yeh **asynchronous** hoti hai, matlab sender aur receiver dono ka ek hi time par online hona zaroori nahi hai.

**• Email Architecture**

```text
[Alice] ---(1) SMTP---> [Sender's Mail Server] ---(2) SMTP---> [Receiver's Mail Server] ---(3) POP3/IMAP---> [Bob]
               (Push)                                (Server -> Server)                           (Pull)

```

**• The 3 Main Components ->**

* **User Agent (UA) ->** Gmail app, Outlook, Thunderbird (email likhne aur padhne ke liye).
* **Mail Server / MTA ->** Mailbox, message queue (emails store aur forward karne ke liye).
* **MAA (Message Access Agent) ->** Pull POP3 / IMAP (receiver ke server se email device par lane ke liye).

**• Working ->**

* Alice apne User Agent (Gmail) par email likh kar send karti hai.
* **SMTP** email ko Alice se Sender's Mail Server par push karta hai.
* Sender's Server internet par Receiver's Server dhoondh kar **SMTP** ke through email wahan bhej deta hai.
* Receiver's Server email ko Bob ke mailbox mein save kar leta hai.
* Jab Bob apna app kholta hai, toh **POP3 / IMAP** server se email pull karke Bob ko dikha deta hai.

**• Role of SMTP (Simple Mail Transfer Protocol)**

* Yeh ek **Push Protocol** hai jo email send karne ke kaam aata hai.
* Yeh **7-bit ASCII** format aur **TCP Port 25** use karta hai.
* Yeh sirf plain English text hi transfer kar sakta hai.

**• Role of IMAP (Internet Message Access Protocol)**

* Yeh ek **Pull Protocol** hai jo server se email read aur manage karne ke kaam aata hai.
* Yeh **Port 143** use karta hai.
* Emails server par hi rehte hain, jisse sabhi devices par inbox sync rehta hai.

**• Role of MIME (Multipurpose Internet Mail Extensions)**

* SMTP sirf plain text bhej sakta hai, isliye MIME non-text data (image, audio, video, Hindi) bhejne ke kaam aata hai.
* Sender side par yeh data ko 7-bit ASCII mein **encode** karta hai aur receiver side par wapas **decode** karta hai.
* `[Non-ASCII Data] -> [MIME Encode] -> [SMTP (7-bit ASCII)] -> [MIME Decode] -> [Original Data]`

**• Mail Message Format (RFC 5322)**

* **Header:** Ismein email ki details hoti hain (`From`, `To`, `CC`, `Subject`, `Date`).
* **Body:** Ismein asli message ya attachment hota hai (Header aur Body ke beech ek blank line hoti hai).
    
2. ⭐ **HTTP and FTP:** Compare HTTP and FTP; explain their purpose and working.  
    **3 papers:** Nov–Dec 2021, Apr–May 2025, Apr–May 2026.
      **Q2. Compare HTTP and FTP. Explain their purpose & working.**

---

**Sol.**

### **(A) HTTP (HyperText Transfer Protocol)**

**• Purpose:**

* HTTP World Wide Web (WWW) ka main protocol hai.
* Yeh Browser (Client) aur Web Server ke beech web pages (HTML, images, videos) transfer karne ke kaam aata hai.
* Yeh **TCP Port 80** (aur secure HTTPS ke liye **Port 443**) use karta hai.

**• Diagram:**

```text
   Client (Browser)                          Web Server (Port 80)
          |                                           |
          |  1. TCP SYN                               |
          | ----------------------------------------> |  1 RTT: TCP Connection
          |  2. SYN + ACK                             |
          | <---------------------------------------- |
          |                                           |
          |  3. ACK + HTTP GET /index.html            |
          | ----------------------------------------> |  1 RTT + file time
          |  4. 200 OK + HTML file                    |
          | <---------------------------------------- |
          |                                           |
          |  5. GET /logo.png (Same Connection)       |
          | ----------------------------------------> |  Persistent Connection
          |  6. 200 OK + image                        |
          | <---------------------------------------- |

```

**• Working:**

* Sabse pehle Browser aur Web Server ke beech **TCP connection** (3-way handshake: SYN, SYN+ACK) banta hai.
* Phir Browser server ko **HTTP Request** (`GET /index.html`) bhejta hai aur Server **HTTP Response** (`200 OK` + HTML file) wapas bhejta hai.
* **Persistent connection** hone ki wajah se, browser usi same connection par baaki files (jaise `GET /logo.png`) bhi bina naya connection banaye download kar leta hai.

---

### **(B) FTP (File Transfer Protocol)**

**• Purpose:**

* FTP ek standard protocol hai jo Client aur Server ke beech files ko **upload** aur **download** karne ke kaam aata hai.
* Yeh do alag-alag ports use karta hai: **Port 21** (Control/Commands ke liye) aur **Port 20** (Data transfer ke liye).

**• Diagram:**

```text
         Client                                      Server
+-----------------------+                   +-----------------------+
|    User Interface     |                   |                       |
+-----------------------+                   |                       |
|   Control Process     | <=== Port 21 ===> |   Control Process     |
|                       | (Control Connect) |                       |
+-----------------------+                   +-----------------------+
| Data Transfer Process | <=== Port 20 ===> | Data Transfer Process |
|                       |  (Data Connect)   |                       |
+-----------------------+                   +-----------------------+

```

**• Working:**

* FTP kaam karne ke liye **do parallel connections** banata hai (Out-of-band):
1. **Control Connection (Port 21):** Sabse pehle user login (username/password) karta hai aur commands (jaise `GET`, `PUT`, `LIST`) bhejta hai. Yeh connection poore session tak open rehta hai.
2. **Data Connection (Port 20):** Jab koi file transfer karni hoti hai, toh yeh connection open hota hai, file transfer karta hai, aur transfer khatam hote hi close ho jata hai.



---

### **(C) HTTP vs FTP Diff**

| Feature | HTTP | FTP |
| --- | --- | --- |
| **Main Purpose** | Web pages (HTML, images) view aur transfer karne ke liye use hota hai. | Client aur Server ke beech files upload aur download karne ke liye use hota hai. |
| **Port No.** | **Port 80** (aur HTTPS ke liye **Port 443**). | **Port 20** (Data ke liye) aur **Port 21** (Control ke liye). |
| **Connections** | Sirf **one connection** (in-band) use karta hai commands aur data dono ke liye. | **Two separate connections** (out-of-band) use karta hai: ek control aur ek data ke liye. |
| **State** | **Stateless** (purani user actions ko yaad nahi rakhta). | **Stateful** (user session, login aur current folder yaad rakhta hai). |
| **Authentication** | Public web pages dekhne ke liye login ki zaroorat nahi hoti. | Files access karne ke liye username aur password ki zaroorat hoti hai. |
| **Best For** | Websites browse karne aur chhoti files transfer karne ke liye. | Badi files ya ek saath multiple files transfer karne ke liye.

 |
    
3. ⭐ **Firewall:** Define a firewall and explain how it works.  
    **3 papers:** Nov–Dec 2021, Nov–Dec 2025, Apr–May 2026.
     **Q3. Define a Firewall and explain how it works.**

---

**Ans.**

**• Definition ->**

* **Firewall** ek network security system (hardware ya software) hai jo incoming aur outgoing network traffic ko monitor aur control karta hai.
* Yeh ek security guard ki tarah kaam karta hai jo **Trusted Internal Network** (jaise aapka PC/Server) aur **Untrusted External Network** (Internet) ke beech ek wall bana kar unauthorized access ko rokta hai.

**• Diagram:**

```text
                         Allowed: HTTPS Reply
                   +------------------------------> +----------------------+
                   |                                |   Internal Network   |
  (  Internet   ) -+-> [ Firewall ]                 |     (Trusted)        |
  ( Untrusted )    |   (Rules Check)                |   - PC 1             |
                   +---X (Blocked: Hacker /         |   - PC 2             |
                          Port Scan)                |   - Server           |
                                                    +----------------------+

```

**• How it works**

* Firewall pre-defined **Security Rules** (ACL - Access Control Lists) ke basis par data packets ko check karta hai.
* Jab bhi koi data packet network mein aata ya jata hai, firewall uska **Source IP, Destination IP, Port Number,** aur **Protocol** check karta hai.
* **Allowed Traffic:** Agar packet rules ke hisaab se safe hai (jaise koi normal `HTTPS reply`), toh firewall use internal network mein jane deta hai.
* **Blocked Traffic:** Agar packet suspicious ya unauthorized hai (jaise `Hacker` ya `Port Scan`), toh firewall use wahin block (drop) kar deta hai.

**• Types of Firewall**

1. **Packet Filtering Firewall:** Yeh sabse basic firewall hai jo har data packet ke header (IP address, port) ko check karke allow ya block karta hai.
2. **Stateful Inspection Firewall:** Yeh active connections ki state (history) ko track karta hai aur sirf trusted connections ke packets ko hi allow karta hai.
3. **Proxy Firewall (Application Level):** Yeh user aur internet ke beech ek middleman ki tarah kaam karta hai aur application data ko deeply check karta hai.
4. **Next-Generation Firewall (NGFW):** Yeh modern firewall hai jisme traditional firewall ke saath Intrusion Prevention (IPS) aur deep packet inspection jaise advanced features hote hain.

**• Advantages & Limitations**

* **Advantages:**
* Hackers aur unauthorized users ko internal network mein aane se rokta hai.
* Malicious traffic aur cyber attacks (jaise port scanning) ko block karta hai.
* Network traffic ko monitor aur log karne mein madad karta hai.


* **Limitations:**
* **Insider Attacks** (agar network ke andar ka hi koi user data chori kare) ko nahi rok sakta.
* Agar koi user pendrive ya email attachment se virus/malware le aaye, toh firewall use detect nahi kar pata.



**• Conclusion**
Firewall kisi bhi network ki **first line of defense** hai. Yeh security rules ka use karke safe traffic ko allow aur dangerous traffic ko block karta hai, jisse hamara internal network aur data safe rehta hai.

    
4. **Cryptography:** Explain cryptography and the different types of keys used.  
    **2 papers:** Nov–Dec 2021, Apr–May 2026.
    **Q4. Cryptography: Explain cryptography and the different types of keys used.**

---

**Ans.**

**• Definition ->**

* **Cryptography** ek technique hai jisme plain readable message (**Plaintext**) ko secret unreadable code (**Ciphertext**) mein badla jata hai, taaki sirf authorized person hi use padh sake.
* Is process mein do main steps hote hain:
* **Encryption:** Plaintext ko Ciphertext mein convert karna (Sender side).
* **Decryption:** Ciphertext ko wapas Plaintext mein convert karna (Receiver side).



**• Diagram:**

```text
  [Plaintext] ---> ( Encryption + Key ) ---> [Ciphertext] ---> ( Decryption + Key ) ---> [Plaintext]
   (Sender)                                   (Unreadable)                                (Receiver)

```

**• Types of Keys Used in Cryptography**

1. **Symmetric Key (Secret Key):**
* Ismein encryption aur decryption dono ke liye **ek hi single key** use hoti hai.
* Sender aur Receiver dono ke paas same key honi chahiye.
* **Example:** AES, DES.
* **Advantage:** Bahut fast hoti hai (bade data ke liye best).
* **Limitation:** Key ko securely share karna mushkil hota hai.


2. **Asymmetric Key (Public & Private Key):**
* Ismein **do alag-alag keys** ka pair use hota hai jo mathematically linked hoti hain:
* **Public Key:** Yeh sabke saath share ki ja sakti hai (mostly **Encryption** ke liye use hoti hai).
* **Private Key:** Yeh sirf owner ke paas secret rehti hai (mostly **Decryption** ke liye use hoti hai).


* **Example:** RSA, ECC.
* **Advantage:** Zyada secure hoti hai kyunki private key share nahi karni padti.
* **Limitation:** Symmetric key ke comparison mein slow hoti hai.


3. **Session Key:**
* Yeh ek **temporary symmetric key** hoti hai jo sirf ek single communication session (jaise ek HTTPS website visit ya online payment) ke liye banti hai.
* Session khatam hote hi yeh key destroy ho jati hai, jisse security aur badh jati hai.



**• Symmetric vs Asymmetric Key (Quick Diff)**

| Feature | Symmetric Key | Asymmetric Key |
| --- | --- | --- |
| **Number of Keys** | 1 Key (Same for both) | 2 Keys (Public + Private) |
| **Speed** | Fast | Slow |
| **Security** | Medium (Key share risk) | High (Private key stays secret) |

**• Conclusion**
Cryptography internet par hamare data (passwords, bank details, messages) ko hackers se bachane ka sabse zaroori tareeka hai. Real life mein (jaise HTTPS mein) **Symmetric** aur **Asymmetric** dono keys ka combination use hota hai taaki speed aur security dono milein.

5. **DNS:** Explain DNS components and its working model.  
    **1 paper:** Apr–May 2025.
  **Q5. DNS: Explain DNS components and its working model.**

---

**Ans.**

**• Definition ->**

* **DNS (Domain Name System)** ko "Phonebook of the Internet" kaha jata hai.
* Yeh human-readable domain names (jaise `[www.google.com](https://www.google.com)`) ko computer-readable **IP Addresses** (jaise `142.250.190.46`) mein translate karta hai.
* Yeh mostly **UDP Port 53** par kaam karta hai.

**• DNS Components (Main Parts)**

1. **Domain Name Space:**
* Yeh ek inverted tree (ulta ped) jaisa hierarchical structure hota hai jisme saare domain names organized rehte hain (Root `.` -> Top-Level Domain `.com`, `.in` -> Second-Level Domain `google`).


2. **DNS Resolver (Recursive Resolver):**
* Yeh client (ISP ya Google DNS `8.8.8.8`) aur DNS servers ke beech middleman hota hai jo user ke liye IP address dhoondh kar lata hai.


3. **Root Name Server:**
* Yeh DNS hierarchy ka top server hai. Yeh direct IP nahi deta, balki **TLD Server** ka address batata hai.


4. **TLD (Top-Level Domain) Name Server:**
* Yeh `.com`, `.org`, `.in`, `.edu` jaise extensions ko manage karta hai aur **Authoritative Server** ka pata batata hai.


5. **Authoritative Name Server:**
* Yeh final server hai jiske paas us specific website ka **actual IP address** store rehta hai.



**• Working Model (Diagram):**

```text
                        (2) Ask Root
                     +----------------> [ Root Server ]
                     |  (3) TLD Info         |
                     | <---------------------+
  (1) www.google.com |
[User] ------------> [DNS Resolver] ---(4) Ask TLD---> [ TLD Server (.com) ]
  ^                  |       ^         (5) Auth Info         |
  |                  |       +-------------------------------+
  |                  |
  | (8) Return IP    |  (6) Ask Authoritative
  +------------------+-----------------------> [ Authoritative Server ]
                                  (7) Final IP       |
                       <-----------------------------+

```

**• Working (Step-by-Step)**

1. **User Query:** User browser mein `[www.google.com](https://www.google.com)` type karta hai. Request pehle local cache check karti hai, phir **DNS Resolver** ke paas jati hai.
2. **Root Server Query:** Resolver **Root Server** se puchta hai. Root Server use `.com` **TLD Server** ka address deta hai.
3. **TLD Server Query:** Resolver `.com` TLD Server se puchta hai. TLD Server use `google.com` ke **Authoritative Server** ka address deta hai.
4. **Authoritative Server Query:** Resolver Authoritative Server se IP mangta hai, aur woh final IP address (`142.250.190.46`) de deta hai.
5. **Final Connection:** Resolver IP address browser ko deta hai (aur future ke liye cache mein save kar leta hai), jisse browser website open kar leta hai.

**• Conclusion**
DNS internet browsing ko bahut aasan banata hai kyunki users ko har website ke mushkil IP numbers yaad rakhne ki zaroorat nahi padti, sirf naam yaad rakhna kaafi hota hai.
  #  ---
  ## short notes

  ### [[CN Unit1 Network Basics Notes.pdf]]  
  ### [[CN Unit2 Data Link Layer Notes.pdf]]
  ### [[CN Unit3 Network Layer Notes.pdf]]
  ### [[CN Unit4 Transport Layer Notes.pdf]]
  ### [[CN Unit5 Application Layer Security Notes.pdf]]
     
   
