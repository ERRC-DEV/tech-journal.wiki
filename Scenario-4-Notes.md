Desired result: All other PCs should be able to ping PC4

### Gathering information
Follow the path

- Use simulation mode to trace the ping from PC0 to PC2
- Packet makes it all the way to PC2
- Packet fails to return to router 3
- PC2 can successfully ping Router 3
- Router 3 must not know how to route back to the other network
- Check routing config
- Using static routing.

Changing to Spot the Difference
- What is different between the configs for Router1 and Router3
- Router 3 only has 1 static route configured and Router 1 has 2
- Add the missing route
- Ping is now successful

![image](https://github.com/user-attachments/assets/e3ba7cf8-279e-4a15-a236-6734733e4f7d)

Problem solved
