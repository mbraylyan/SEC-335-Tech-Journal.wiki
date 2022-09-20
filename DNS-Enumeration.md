## Activity

The activity involved doing a number of DNS scans, zone transfers, and usage of nmap.

### Deliverables

1. The deliverable asked for a modification of a previously written port-scanning script. The script is linked, and the output is below. 

<img width="357" alt="3 1 deliv 1" src="https://user-images.githubusercontent.com/71139353/191149107-0c89e444-15cf-4fcc-b55c-05b8bc4614cc.PNG">

2. The deliverable asked to send the results of the prior script to a file, and to correctly update github. I've omitted a screenshot because I don't believe it's necessary to the documentation of the particular activity, but the files can be found in ``week3`` of the repository.

3. The deliverable involved writing a bash script that performed a targeted ``nslookup`` with a specified network prefix and DNS server. The script is linked, and the output is below.

<img width="338" alt="3 1 deliv 3" src="https://user-images.githubusercontent.com/71139353/191149422-bd4c68a6-0b8e-4d98-a513-c2f78f6a2aea.PNG">

4. The code for the script used for deliverable 3, which is linked in the prior deliverable.

5. The deliverable involved using a more advanced nmap scan with the following features: skipped host discovery, reporting **only** open ports, scanning for a single TCP port across the entire network, and sending the output to a file, which would be grepped to receive an understandable output.

<img width="337" alt="3 1 deliv 5" src="https://user-images.githubusercontent.com/71139353/191149625-c05c9ec6-9dee-4eeb-a3aa-655278512cf4.PNG">

6. The deliverable asked for a reverse lookup with ``nmap -sL``, and a filter to make the output easily understandable.

![image](https://user-images.githubusercontent.com/71139353/191149845-e1784904-e560-49a9-87b2-eddccb551f68.png)

7. The deliverable involved using a zone transfer, with a [fantastic provided resource](https://digi.ninja/projects/zonetransferme.php) and the proper parsing of an output file using grep, awk and regex.

![image](https://user-images.githubusercontent.com/71139353/191150007-79c515c3-b541-42b4-a462-1064479fd73e.png)

## Reflection

The activity wasn't super difficult. The things that caused me the most trouble were solved after I took a break and re-examined what was being asked of me. I struggled a lot with the last deliverable and using regex. I really have no clue how long I spent trying to comprehend it after I found a workable answer. I still hardly understand regex.