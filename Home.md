Welcome to the miscellaneous wiki!
1. [Solarflare ef_vi](https://github.com/clarancepeng/miscellaneous/blob/master/ef_vi_receive.h)

***

   onload test
   * Capture the packet
***

     ./efsink -d p3p1 udp:239.1.1.3:51001 udp:239.1.1.3:51002 udp:239.1.1.3:51003
   * server side

***

     onload --profile=latency-best taskset -c 1 ./sfnt-pingpong --maxms=10000 --affinity 1,1
   * client

***

     onload --profile=latency-best taskset -c 1 ./sfnt-pingpong --maxms=10000 --affinity 1,1 udp 127.0.0.1
2. tcpdump Usage
  *  tcpdump -i p3p1
  *  tcpdump -Xvnlps0 -i p3p1
  *  tcpdump -Xvnlps0 -i p3p1 udp dst port 51004
  *  tcpdump -Xvnlps0 -i p3p1 udp src port 51004

3. hkex listed securities
https://www.hkex.com.hk/eng/services/trading/securities/securitieslists/ListOfSecurities.xlsx

4. cubic spline
https://people.math.sc.edu/Burkardt/cpp_src/spline/spline.html

5. kill process in linux
echo $(ps aux | grep 'zabbix' | awk '{print $2}')
kill $(ps aux | grep 'zabbix' | awk '{print $2}')

6. Websocket Client(Jetty)
https://www.eclipse.org/jetty/documentation/current/jetty-websocket-client-api.html

7. US Stocks Lists
* NASDAQ
### https://old.nasdaq.com/screening/companies-by-name.aspx?letter=0&exchange=nasdaq&render=download
* AMEX
### https://old.nasdaq.com/screening/companies-by-name.aspx?letter=0&exchange=amex&render=download
* NYSE
### https://old.nasdaq.com/screening/companies-by-name.aspx?letter=0&exchange=nyse&render=download

6. China-Hongkong Stock Connect
### https://www.hkex.com.hk/Mutual-Market/Stock-Connect/Eligible-Stocks/View-All-Eligible-Securities?sc_lang=en

7. github 10054
### git config http.sslVerify "false"

8. mmap example
https://linuxhint.com/using_mmap_function_linux/