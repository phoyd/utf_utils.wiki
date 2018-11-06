Tests are taken from https://github.com/BobSteagall/utf_utils. Timing done with `utf_utils_test -dd test_data`
# Results for Ryzen 1700x, gcc-7

## UTF8->UTF32 conversion. Times are msec

| file\algo| iconv | llvm | av | std::codecvt | Boost::Text | hoehrmann | *phoyd* | kewb-basic | kewb-fast | kewb-sse |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| english_wiki.txt | 650 | 956 | 780 | 1287 | 264 | 540 | 131 | 232 | 159 | 48 |
| chinese_wiki.txt | 642 | 930 | 817 | 1121 | 393 | 600 | 213 | 333 | 255 | 187 |
| hindi_wiki.txt | 676 | 978 | 839 | 980 | 464 | 648 | 252 | 364 | 295 | 228 |
| japanese_wiki.txt | 617 | 808 | 790 | 1173 | 443 | 591 | 235 | 321 | 264 | 210 |
| korean_wiki.txt | 699 | 1026 | 863 | 955 | 452 | 663 | 238 | 394 | 285 | 192 |
| portuguese_wiki.txt | 663 | 974 | 804 | 1131 | 297 | 550 | 153 | 283 | 188 | 80 |
| russian_wiki.txt | 666 | 1003 | 797 | 1309 | 412 | 631 | 249 | 374 | 278 | 198 |
| swedish_wiki.txt | 667 | 971 | 794 | 975 | 300 | 561 | 166 | 278 | 192 | 86 |
| stress_test_0.txt | 614 | 930 | 761 | 898 | 202 | 508 | 122 | 235 | 152 | 29 |
| stress_test_1.txt | 408 | 456 | 626 | 834 | 416 | 506 | 189 | 252 | 253 | 256 |
| stress_test_2.txt | 443 | 593 | 686 | 735 | 361 | 508 | 189 | 235 | 223 | 446 |
| hindi_wiki_in_english.txt | 646 | 943 | 769 | 1088 | 268 | 521 | 131 | 236 | 163 | 50 |
| hindi_wiki_in_russian.txt | 671 | 1013 | 790 | 900 | 414 | 635 | 222 | 368 | 278 | 202 |
| kermit.txt | 656 | 990 | 809 | 887 | 351 | 585 | 173 | 318 | 226 | 136 |
| z1_kosme.txt | 882 | 975 | 798 | 1370 | 339 | 510 | 196 | 292 | 214 | 102 |
| z1_ascii.txt | 947 | 1014 | 829 | 1274 | 262 | 448 | 200 | 279 | 213 | 59 |

## UTF8->UTF16 conversion. Times are msec.

| file\algo| iconv | llvm | std::codecvt | Boost::Text | hoehrmann | *phoyd* | kewb-basic | kewb-fast | kewb-sse |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| english_wiki.txt | 640 | 857 | 991 | 511 | 287 | 139 | 349 | 158 | 33 |
| chinese_wiki.txt | 640 | 801 | 851 | 624 | 388 | 232 | 427 | 278 | 166 |
| hindi_wiki.txt | 649 | 841 | 857 | 680 | 449 | 268 | 472 | 303 | 240 |
| japanese_wiki.txt | 610 | 716 | 957 | 653 | 379 | 239 | 415 | 289 | 226 |
| korean_wiki.txt | 678 | 885 | 902 | 690 | 447 | 241 | 488 | 301 | 202 |
| portuguese_wiki.txt | 667 | 893 | 919 | 534 | 326 | 162 | 395 | 191 | 70 |
| russian_wiki.txt | 666 | 866 | 1074 | 645 | 448 | 260 | 477 | 308 | 217 |
| swedish_wiki.txt | 668 | 892 | 923 | 551 | 341 | 166 | 398 | 200 | 78 |
| stress_test_0.txt | 629 | 856 | 904 | 507 | 276 | 131 | 337 | 148 | 15 |
| stress_test_1.txt | 409 | 428 | 498 | 632 | 268 | 328 | 303 | 302 | 300 |
| stress_test_2.txt | 445 | 549 | 546 | 560 | 277 | 190 | 341 | 258 | 456 |
| hindi_wiki_in_english.txt | 642 | 862 | 909 | 523 | 300 | 141 | 356 | 168 | 38 |
| hindi_wiki_in_russian.txt | 674 | 871 | 879 | 655 | 464 | 232 | 480 | 316 | 221 |
| kermit.txt | 662 | 876 | 905 | 606 | 376 | 178 | 438 | 244 | 139 |
| z1_kosme.txt | 941 | 900 | 1076 | 579 | 352 | 195 | 415 | 234 | 104 |
| z1_ascii.txt | 1077 | 947 | 1297 | 546 | 272 | 195 | 423 | 208 | 56 |
