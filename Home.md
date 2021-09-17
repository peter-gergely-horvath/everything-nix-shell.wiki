Welcome to the everything-nix-shell wiki!

This space is a summary of scripts, commands I found useful during my daily work.




## Extracting `hadoop.auth` cookie using curl

If you need to access a Hadoop admin interface (e.g. Oozie or Yarn Web UIs),
and your desktop is in a different Kerberos realm than the Hadoop services,
your local browser will not be able to authenticate.

In such cases `curl` can come to the rescue: it supports SPNEGO and can
store the cookie it received. Which in turn can be added to the local desktop 
browser cookie store.

Substitute $THE_URL with your own Hadoop admin URL 

    curl -i --negotiate --cookie cookie.txt --cookie-jar cookie.txt -u : $THE_URL
    awk '/hadoop.auth/{print gensub(/(["])?([^"]+)(["])?/, "\\2", "g", $7)}' cookie.txt

Add the output of awk to your browser session via Developer Tools as a cookie named `hadoop.auth`
and refresh the page.


