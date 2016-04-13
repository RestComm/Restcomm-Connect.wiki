# Load Testing on Docker

I've been conducting load tests to distinguish performance between RestComm  binary versus RestComm-Docker image.
For this effect, I developed a RestComm application that performs a Gather and then Says the digit pressed by the caller. The call duration is 6 seconds.

I setup an EC2 m3.2xlarge instance with specifications as shown below. This instance type is preferred mainly because of the increased number of cores. They greatly contribute to better RestComm performance, since the Media Server allocates a number of threads proportional to the number of available cores.


Model      | vCPU | Mem (GiB) | SSD Storage (GB)|
-----------|------|-----------|-----------------|
m3.medium  | 1    | 3.75      | 1 x 4           | 
m3.large   | 2    | 7.5       | 1 x 32          |
m3.xlarge  | 4    | 15        | 2 x 40          |
**m3.2xlarge** | **8**    | **30**        | **2 x 80**          |


Before running the tests, I configured RestComm as follows:

- Set logging threshold to ERROR (both JBoss and AKKA)
- Configure Media Server's resources pool ($MS_HOME/deploy/server-beans.xml) to accommodate load peaks by increasing the initial size of resources pools (endpoints, players, connections, etc).
- Increase MGCP timeout on restcomm.xml to 1000ms (from 500).
- Configure JVM for both RestComm and Media Server as

`JAVA_OPTS="-Xms8g -Xmx8g -Xmn512m -XX:+CMSIncrementalPacing -XX:CMSIncrementalDutyCycle=100 -XX:CMSIncrementalDutyCycleMin=100 -XX:+UseConcMarkSweepGC -XX:+CMSIncrementalMode -XX:MaxPermSize=512m"`


The list of results from the binary load tests is the following:

<table>
  <tbody>
    <tr>
      <th align="center">Concurrent Calls</th>
      <th align="center">Call Rate (cps)</th>
      <th align="center">Total Calls</th>
      <th align="center">Successful</th>
      <th align="center">Failed</th>
      <th align="center">Comments</th>
    </tr>
    <tr>
      <td>86</td>
      <td>10</td>
      <td>20000</td>
      <td>20000</td>
      <td>0</td>
      <td></td>
    </tr>
    <tr>
      <td>150</td>
      <td>50</td>
      <td>50000</td>
      <td>50000</td>
      <td>0</td>
      <td></td>
    </tr>
    <tr>
      <td>167</td>
      <td>20</td>
      <td>50000</td>
      <td>50000</td>
      <td>0</td>
      <td></td>
    </tr>
    <tr>
      <td>200</td>
      <td>30</td>
      <td>50000</td>
      <td>50000</td>
      <td>0</td>
      <td></td>
    </tr>
    <tr>
      <td>260</td>
      <td>30</td>
      <td>50000</td>
      <td>49954</td>
      <td>46</td>
      <td>- 46 timeouts, because SIPp did not receive BYE<br>
          - logs in RestComm show SIP Servlet exception when sending BYE<br>
          - no errors in media server side</td>
    </tr>
    <tr>
      <td>300 (peak 355)</td>
      <td>30</td>
      <td>100000</td>
      <td>66744</td>
      <td>18678</td>
      <td>- Aborted test after 85422 calls<br>
          - After 50k calls, MGCP timeouts started to happen<br>
          - From that moment on, results got worse and CPU leak soon rendered MS unresponsive</td>
    </tr>
    <tr>
      <td>250</td>
      <td>50</td>
      <td>44020</td>
      <td>31824</td>
      <td>12196</td>
      <td>- mgcp timeouts<br>- no errors on MS log<br>- MS CPU leak (prevented test from continue running)</td>
    </tr>
  </tbody>
</table>

The best result I could obtain was **260 concurrent calls** with a call rate of **30 calls per second**. Although I've got **46 failures**, these happened because RestComm was unable to send a BYE back to SIPp, which means that in practice the call was established successfully but only failed to hang up in elegant manner.
Loads higher than this would start to generate MGCP timeouts from the Media Server, which would lead to a CPU leak that would soon enough degenerate the quality of the tests and ultimately leave the Media Server unresponsive.

Finally, I performed the same round of tests for the RestComm-Docker image, using similar configuration as described above. One detail worth mentioning is that Docker was operating in host mode (--net=host) instead of default bridge mode, because of [well known performance issues](https://github.com/docker/docker/issues/7857).
The highest load I could test that would result in a clean run was **60 concurrent calls** with a call rate of **15 calls per second**. Quite a performance hit.

## Conclusions

My conclusion so far is that Docker is imposing a performance penalty on RestComm-Docker image. It might help to investigate well-known issues and bottlenecks inherent of Docker and what workarounds are currently adopted by community.
For example, setting Docker container to run in host mode help to obtain better performance and reduces memory consumption compared to bridged mode.
Also, it may be worth to investigate Docker performance using OverlayFS filesystem as described in [here]( https://docs.docker.com/engine/userguide/storagedriver/overlayfs-driver/#overlayfs-and-docker-performance)

On the other side, improving the responsiveness of the Media Server’s MGCP stack will help reducing the number of timeouts which will surely help prevent the CPU leak. That would surely translate in better test results and even allow to increase the call rates. Media Server issues to keep an eye on: [#109](https://github.com/RestComm/mediaserver/issues/109), [#58](https://github.com/RestComm/mediaserver/issues/58), [#60](https://github.com/RestComm/mediaserver/issues/60), [#92](https://github.com/RestComm/mediaserver/issues/92).
