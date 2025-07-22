# Network visualizer
## Navigate through the Hamburger menu in top left of the OCI home and Go to 'Networking' --> 'Network visualizer'. 
<img width="1918" height="801" alt="image" src="https://github.com/user-attachments/assets/22d19a81-a9cd-4cc5-b3df-b2ca229e2104" />
## Select Compartment and we can see the available networks in our VCN.
<img width="1220" height="725" alt="image" src="https://github.com/user-attachments/assets/9b44bcf7-ec62-4bb1-8afd-4cd1c64e4c1c" />

# Network Path Analyzer
## Navigate through the Hamburger menu in top left of the OCI home and Go to 'Networking' --> 'Network Path Analyzer'. 
<img width="1734" height="678" alt="image" src="https://github.com/user-attachments/assets/729c05d8-2953-4242-9187-6e8d803a2170" />

## Click on create path analysis
<img width="1734" height="548" alt="image" src="https://github.com/user-attachments/assets/38fad8c1-0a75-43c2-b3e2-7b06d80a3b37" />

## Give name, select Compartment and protocol
<img width="1698" height="556" alt="image" src="https://github.com/user-attachments/assets/f5538981-a991-41fb-891b-9dac85ef4c02" />

# Select Source type in source
<img width="1698" height="556" alt="image" src="https://github.com/user-attachments/assets/30a15dbf-4add-450f-a1fe-50df0844a5da" />

## Select compute instance, VNIC & source IP address
<img width="1698" height="719" alt="image" src="https://github.com/user-attachments/assets/fe250bb3-bc78-4426-87a2-6282eb9e70a7" />

# Now, select Destination type in Destination, compute instance, VNIC,Destination IP address & Destination port
<img width="899" height="793" alt="image" src="https://github.com/user-attachments/assets/b3ed4362-2770-46e0-aae7-09e7f877a861" />

## Select Direction of analysis an then click Run Analysis
<img width="899" height="846" alt="image" src="https://github.com/user-attachments/assets/92a2be82-bc0e-4808-b1d6-66951a8ea574" />

## Errored out 
<img width="1619" height="802" alt="image" src="https://github.com/user-attachments/assets/2630f83f-4ed7-41ac-9aa8-464b04c902a9" />

## Researched, ingress rule is configured with port: 22 for TCP , but I tested it for port : 80 which triggered to be a failure in connection.
<img width="1610" height="778" alt="image" src="https://github.com/user-attachments/assets/e66ee9c8-167b-492c-bef4-73546e3808fa" />

<img width="1619" height="802" alt="image" src="https://github.com/user-attachments/assets/6d2f0c83-46a3-403a-82cf-8ef97261d6ab" />

## identified that issue with Port no., fixed it and Ran the analysis 
<img width="1610" height="778" alt="image" src="https://github.com/user-attachments/assets/88555028-9cea-4266-a7d3-e5af527f9d4a" />

<img width="1610" height="778" alt="image" src="https://github.com/user-attachments/assets/4aa0ace7-6175-4b23-a2ef-dd23b6b420f7" />



