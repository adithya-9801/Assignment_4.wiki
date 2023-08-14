## 1. Open the pcap file “tcp” in Wireshark to answer the following questions.

_a. What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?_

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/038a41e7-47a6-488d-b45a-c78f753ed671)


_b. What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection?_

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/edc64226-8773-4689-bfd6-ebe0cd62957a)

_c.What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment?_

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/87932867-8237-48c7-ab1c-461ddd2db979)

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/facbc718-ee9f-4bb5-8226-4a332e2915b4)

_d. What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment?_

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/a9c2a58b-2c4b-4ba0-8e79-bc454a9fcc68)

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/2524a73b-7b63-44fa-8db5-a8c4ce87ee13)


_e. What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field._

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/e5c24766-6e77-42d2-8930-5530107d6d5e)



_f. Plot the RTT graph using Wireshark._

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/cd46fb19-6437-4eb1-9fc1-511642af7e4b)

_g. What is the length of each of the first six TCP segments (HTTP POST)?_

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/dd1443e7-57f0-439f-af49-e11b4b0420f4)

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/f12dd708-1d26-4de0-8e24-ed0c2cc45cae)


_h. Are there any retransmitted segments in the trace file? What did you check for (in the trace) in order to answer this question?_

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/e85d6e05-e495-4c84-bb82-e6b1b45ed6e3)

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/e45c00c3-39e6-42ae-8c01-32b5ba309f01)



_There's no retransmitted segments in the trace files since the time sequence graph, the sequence numbers are increasing._

`If the initial round trip time (i-RTT) is same for the first 5 packets then it can also be considered as no retransmission.`




_i. What is the throughput (bytes transferred per unit time) for the TCP connection? Explain how you calculated this value._


![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/5c9a58fc-10cc-4e40-a8a5-16bebddcfea9)

_Throughput is the Calculation of successful data transferred from source to destination within the time period. Higher Throughput means reliable fast data transfer, to calculate the Throughput in wireshark, Take the First ACK Packet (1 Byte No.4 Segment) and Last ACK Packet (164091 Bytes No.203 Segment), Find Difference Between Them Total Data = 164091 - 1 = 164090. Total Transmission time can be calculated by the Difference of Time in First ACK Segment (0.026477 seconds in No.4 Segment) and the Time in Last ACK Segment (5.455830 seconds in No.203 Segment), Therefore Total time is 5.455830 - 0.026477 = 5.4294. Therefore, Throughput of this TCP Connection = Total Data Transmitted / Total Time._

`Throughput = 164090 / 5.4294 = 30222 Bytes/Sec.`


## 2. Open the pcap file “udp” in Wireshark to answer the following questions:

_j. Select one UDP packet from your trace. From this packet, determine how many fields the are in the UDP header. Name these fields._


![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/ef0711ce-4a59-4805-90e6-d819c59563f0)


_k. By consulting the displayed information in Wireshark’s packet content field for this packet, determine the length (in bytes) of each of the UDP header fields._


![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/b8e3eae3-f61d-4fc6-b8d4-512c4c8a5025)


_l. The value in the Length field is the length of what? Verify your claim with your captured UDP packet._


![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/f53dea5d-4c53-460d-bbe1-67d2a78ec71c)



_m. What is the protocol number for UDP? Give your answer in both hexadecimal and decimal notation._

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/0028dc81-266a-468c-b94e-b1c790fa4369)


_n. Examine a pair of UDP packets in which your host sends the first UDP packet and the second UDP packet is a reply to this first UDP packet. (Hint: for a second packet to be sent in response to a first packet, the sender of the first packet should be the destination of the second packet). Describe the relationship between the port numbers in the two packets._

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/d277973c-5715-4358-a8de-1ccc40e9a8da)

![image](https://github.com/adithya-9801/Assignment_4/assets/103358857/e176cc4f-4536-4f9c-be80-8a1594bb713f)




















