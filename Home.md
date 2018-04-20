Welcome to the slack_irc_rt_gate wiki!

***
##JIS X 0208 <-> Unicode WAVE DASH solution

`
 data2 = '～'.replace('～','\u301C').encode('iso2022_jp_ext')
`
`
    @staticmethod
    def regularize(str_str):
        bin1 = str_str.encode('CP932', errors="replace")
        bin_str1 = bin1.decode('shift_jis', errors="replace")
        return bin_str1
`