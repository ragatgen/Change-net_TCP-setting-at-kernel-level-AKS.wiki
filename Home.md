Welcome to the Change-net_TCP-setting-at-kernel-level-AKS wiki!

The changes made to the TCP keepalive settings (net.ipv4.tcp_keepalive_time and net.ipv4.tcp_keepalive_intvl) are designed to optimize how TCP connections are maintained and monitored, specifically by reducing the time before the system checks whether a connection is still alive. Let me explain the purpose of these settings and how they help avoid application issues like delays and timeouts.

TCP Keepalive Settings:
net.ipv4.tcp_keepalive_time (30 seconds):

This setting controls the amount of idle time before the first TCP keepalive packet is sent to check whether the connection is still alive.
The default is usually 7200 seconds (2 hours). By reducing this to 30 seconds, you make the system detect idle connections much sooner.
net.ipv4.tcp_keepalive_intvl (30 seconds):

This parameter sets the interval between subsequent TCP keepalive packets if no acknowledgment is received after the first keepalive packet.
The default is 75 seconds, but in your case, it's reduced to 30 seconds to retry faster.
How These Changes Help:
Faster Detection of Unresponsive Connections:

By lowering the tcp_keepalive_time to 30 seconds, the system will check if a connection is still alive much earlier than it normally would. This is particularly important in distributed applications or systems with varying network conditions (like AKS clusters), where connections might become stale without immediate notice.
For applications that rely on long-running connections, such as databases or APIs, detecting idle or broken connections early can prevent unexpected behavior, such as timeouts or long delays when trying to reconnect.
More Responsive Recovery from Network Issues:

In distributed systems or cloud environments like AKS, network disruptions are more common (e.g., packet loss, node failures, or underlying infrastructure issues). By sending keepalive probes every 30 seconds instead of waiting for long periods, the system can identify broken or unreachable nodes much faster.
This minimizes the time spent waiting for a response from a node that is no longer available, reducing overall delays for the application.
Avoiding Timeouts and Delays:

Applications often have connection timeouts set at the application layer. Without the adjusted keepalive settings, the application might continue trying to use a dead connection, leading to timeouts or delays in processing.
With the faster detection enabled by these settings, the kernel proactively closes dead connections and informs the application, allowing it to reconnect or handle the failure immediately, improving the resilience and responsiveness of the application.
Impact on Load Balancers and Proxies:

In many cloud environments, load balancers and proxies are used to route traffic. These components might have their own connection timeout settings. If a connection becomes stale but isn’t closed by the underlying system, the load balancer might drop it after its timeout, causing client applications to experience failures.
By ensuring the connections are monitored more frequently via keepalive packets, this reduces the likelihood of abrupt disconnections caused by inactivity, maintaining a more stable and reliable connection with external clients or services.
Real-World Benefits:
Reducing User-Perceived Latency:

End users or clients relying on services deployed in the AKS cluster will notice fewer delays or connection resets, as dead connections are identified and cleared faster.
Improved Stability for Microservices:

In microservices-based architectures, where services frequently communicate over the network, faster detection and recovery from broken connections improve the overall robustness of the system.
Proactive Error Handling:

Applications can recover faster from network issues, reducing the number of errors or timeouts seen by end-users, improving uptime and the overall user experience.
In Summary:
Purpose of the Change: To reduce the time taken by the system to detect and handle idle or broken TCP connections, ensuring faster recovery and reducing the risk of timeouts or long delays.
How It Helps: By sending keepalive probes more frequently, the system can identify dead connections sooner, allowing the application to handle the issue proactively, thus preventing delays, timeouts, and improving the stability of long-running or distributed applications.
