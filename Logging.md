http://www.nsnam.org/docs/release/3.19/doxygen/group__logging.html#details  
```
http://www.nsnam.org/docs/release/3.19/doxygen/group__logging.html#details
All logging messages are disabled by default. To enable selected logging messages, use thens3::LogComponentEnable function or use the NS_LOG environment variable
There are currently seven levels of log messages of increasing verbosity defined in the system.
• LOG_ERROR — Log error messages (associated macro: NS_LOG_ERROR);
• LOG_WARN — Log warning messages (associated macro: NS_LOG_WARN);
• LOG_DEBUG — Log relatively rare, ad-hoc debugging messages (associated macro: NS_LOG_DEBUG);
• LOG_INFO — Log informational messages about program progress (associated macro: NS_LOG_INFO);
• LOG_FUNCTION — Log a message describing each function called (two associated macros:
NS_LOG_FUNCTION, used for member functions, and NS_LOG_FUNCTION_NOARGS, used for static
functions);
• LOG_LOGIC – Log messages describing logical flow within a function (associated macro: NS_LOG_LOGIC);
• LOG_ALL — Log everything mentioned above (no associated macro).
 
export 'NS_LOG=UdpEchoClientApplication=level_all|prefix_func|prefix_time:UdpEchoServerApplication=level_all|prefix_func|prefix_time'
export 'NS_LOG=UdpEchoServerApplication=level_all|prefix_time'
export 'NS_LOG=*=level_all|prefix_func|prefix_time'
```

```
./waf --run scratch/first > log.out 2>&1
http://habrahabr.ru/post/138591/
```

```
./waf --run "scratch/first --PrintAttributes=ns3::PointToPointNetDevice"
Waf: Entering directory `/home/andrew667/soft/ns-allinone-3.19/ns-3.19/build'
Waf: Leaving directory `/home/andrew667/soft/ns-allinone-3.19/ns-3.19/build'
'build' finished successfully (1.444s)
Attributes for TypeId ns3::PointToPointNetDevice
    --ns3::PointToPointNetDevice::Mtu=[1500]
        The MAC-level Maximum Transmission Unit
    --ns3::PointToPointNetDevice::Address=[ff:ff:ff:ff:ff:ff]
        The MAC address of this device.
    --ns3::PointToPointNetDevice::DataRate=[32768bps]
        The default data rate for point to point links
    --ns3::PointToPointNetDevice::ReceiveErrorModel=[0]
        The receiver error model used to simulate packet loss
    --ns3::PointToPointNetDevice::InterframeGap=[+0.0ns]
        The time to wait between packet (frame) transmissions
    --ns3::PointToPointNetDevice::TxQueue=[0]
        A queue to use as the transmit queue in the device.
```

```
./waf --run "scratch/vanet3 --PrintAttributes=ns3::WifiNetDevice"
Waf: Entering directory `/home/andrew667/soft/ns-allinone-3.19/ns-3.19/build'
Waf: Leaving directory `/home/andrew667/soft/ns-allinone-3.19/ns-3.19/build'
'build' finished successfully (1.428s)
Attributes for TypeId ns3::WifiNetDevice
    --ns3::WifiNetDevice::Mtu=[2296]
        The MAC-level Maximum Transmission Unit
    --ns3::WifiNetDevice::Channel=[0]
        The channel attached to this device
    --ns3::WifiNetDevice::Phy=[0]
        The PHY layer attached to this device.
    --ns3::WifiNetDevice::Mac=[0]
        The MAC layer attached to this device.
    --ns3::WifiNetDevice::RemoteStationManager=[0]
        The station manager attached to this device
./waf --run "scratch/first --ns3::PointToPointNetDevice::DataRate=5Mbps"
```