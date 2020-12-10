## Synopsis
```
# sctp_server.rb
require 'sctp/socket'

begin
  socket = SCTP::Socket.new
  socket.bind(:port => 42000, :addresses => ['10.0.4.5', '10.0.5.5'])
  socket.set_initmsg(:output_streams => 5, :input_streams => 5, :max_attempts => 4)
  socket.subscribe(:data_io => true, :authentication => true)
  socket.listen

  while true
    data = socket.recvmsg
    puts "AssociationID: " + socket.association_id.to_s
    puts data
  end
ensure
  socket.close
end
```

```
# client_sctp.rb
begin
  socket = SCTP::Socket.new
  struct = socket.connect(:port => port, :addresses => ['10.0.4.5', '10.0.5.5'])

  socket.send(:message => "Hello, World!")
  socket.send(:message => "Hello again!", :association_id => struct.association_id)
ensure
  socket.close
end
```

## Articles of Note

https://www.linuxjournal.com/article/9749

https://docs.oracle.com/cd/E19120-01/open.solaris/817-4415/sockets-19/index.html

https://grothoff.org/christian/teaching/2012/2097/sctp.pdf

## Ubuntu

`sudo apt-get install libsctp-dev lksctp-tools`
