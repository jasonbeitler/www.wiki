Setting up DNSCrypt

I will assume you already have brew for OS X installed.

1. `$brew install dnscrypt-proxy --with-plugins`<BR>
2. `$sudo cp -fv /usr/local/opt/dnscrypt-proxy/*.plist /Library/LaunchDaemons`<BR>
3. `$sudo chown root /Library/LaunchDaemons/homebrew.mxcl.dnscrypt-proxy.plist`<BR>
4. `$sudo vim +15 /Library/LaunchDaemons/homebrew.mxcl.dnscrypt-proxy.plist`<BR>
5. You need to change line 15 to the following <BR>
`--resolvers-list=/usr/local/opt/dnscrypt-proxy/share/dnscrypt-proxy/dnscrypt-resolvers.csv`<BR>
6. Add line 16 <BR>
`<string>--resolver-name=ns0.dnscrypt.is</string>`
7. `$sudo launchctl load /Library/LaunchDaemons/homebrew.mxcl.dnscrypt-proxy.plist`
8. Point your DNS to 127.0.0.1

That is it you are good to go. Now you have the freedom of not being tracked and the best part your DNS request are encrypted.