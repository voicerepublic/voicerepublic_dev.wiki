This page is VR's knowledge base on Flash.

## Developing Flash

When developing Flash it is helpful to install Adobe's Flash Debug Player, which is rather difficult in Linux, but supposed to be pretty easy on Mac!

https://www.adobe.com/support/flashplayer/downloads.html

## How to Compile Flash

Install Flex

    http://www.adobe.com/devnet/flex/flex-sdk-download.html

Unpack and make `bin` available in your PATH.

Run

    rake build:flash

## avconv & Flash

### List all codec of avconv

    avconv -codecs
                                                                      
#### Here are the relevant parts

    avconv version 0.8.13-6:0.8.13-1, Copyright (c) 2000-2014 the Libav developers
      built on Jun 28 2014 17:50:37 with gcc 4.7.2                                      
    Codecs:                                                                             
     D..... = Decoding supported                                                        
     .E.... = Encoding supported                                                        
     ..V... = Video codec                                                               
     ..A... = Audio codec                                                               
     ..S... = Subtitle codec                                                            
     ...S.. = Supports draw_horiz_band                                                  
     ....D. = Supports direct rendering method 1                                        
     .....T = Supports weird frame truncation                                           
     ------                                                                             
     DEA D  libspeex        libspeex Speex                                              
     DEA D  nellymoser      Nellymoser Asao         

## And then there is Nellymoser :skull: 

These are test talks recorded with Nellymoser:

* https://staging.voicerepublic.com/talks/3267
* https://staging.voicerepublic.com/talks/3266
* https://staging.voicerepublic.com/talks/3268

Of course it would be nice to find a solution for the precursor to transcode Nellymoser FLV files, but that's hard. That said, it seems "nellynomore" can do it, but the project is rather old.

