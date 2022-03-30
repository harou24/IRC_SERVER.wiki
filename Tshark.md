write
sudo tshark -i docker0 -w test.pcap

read
sudo tshark -r test.pcap -T json | grep "irc"