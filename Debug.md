How to debug

Sadly there is no easy way to generate stats for the whole tcp connection in ns3.

For now I use https://github.com/teto/ns3-testing

Look into the source for TcpSocketBase::SetupTracing 