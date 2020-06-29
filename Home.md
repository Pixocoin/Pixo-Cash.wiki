# Welcome to the PixoCash wiki!

### RPC Commands:

### addmultisigaddress <'["key","key"]'> [account]
### backupwallet
### createrawtransaction [{"txid":txid,"vout":n},...] {address:amount,...}
### decoderawtransaction
### dumpprivkey
### getaccount
### getaccountaddress
### getaddressesbyaccount
### getbalance [account] [minconf=1]
### getblock
### getblockcount
### getblockhash
### getblocktemplate [params]
### getconnectioncount
### getdifficulty
### getgenerate
### gethashespersec
### getinfo
### getmininginfo
### getnetworkhashps [blocks]
### getnewaddress [account]
### getpeerinfo
### getrawmempool
### getrawtransaction [verbose=0]
### getreceivedbyaccount [minconf=1]
### getreceivedbyaddress [minconf=1]
### gettransaction
### getwork [data]
### getworkex [data, coinbase]
### help [command]
### importprivkey [label]
### keypoolrefill
### listaccounts [minconf=1]
### listreceivedbyaccount [minconf=1] [includeempty=false]
### listreceivedbyaddress [minconf=1] [includeempty=false]
### listsinceblock [blockhash] [target-confirmations]
### listtransactions [account] [count=10] [from=0]
### listunspent [minconf=1] [maxconf=999999]
### move [minconf=1] [comment]
### sendfrom [minconf=1] [comment] [comment-to]
### sendmany {address:amount,...} [minconf=1] [comment]
### sendrawtransaction
### sendtoaddress [comment] [comment-to]
### setaccount
### setgenerate [genproclimit]
### setmininput
### settxfee
### signmessage
### signrawtransaction [{"txid":txid,"vout":n,"scriptPubKey":hex},...] [,...] [sighashtype="ALL"]
### stop
### validateaddress
### verifymessage
### walletlock
### walletpassphrase
### walletpassphrasechange
