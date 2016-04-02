# Arguments

`optional arguments:`
  `-h, --help            show this help message and exit`
  `-mp3 mp3_file         The .mp3 file you want to split.`
  `-yt youtube_url       The YouTube video url you want to download and split.`
  `-a ARTIST, --artist ARTIST`
                        `Specify the artist that the mp3s will be ID3-tagged`
                        `with. Default: no tag`
  `-A ALBUM, --album ALBUM`
                        `Specify the album that the mp3s will be ID3-tagged`
                        `with. Default: no tag`
  `-t TRACKS, --tracks TRACKS`
                        `Specify the tracks file. Default: tracks.txt`
  `-f FOLDER, --folder FOLDER`
                        `Specify the folder the mp3s will be put in. Default:`
                        `splits/`
  `-d, --duration        Specify track time format will use the duration of`
                        `each individual song. Default: False`
  `-th, --threaded       Specify the script should use threads. Default: False`
  `--num-threads NUM_THREADS`
                        `Specify the (whole/non-negative) number of threads the`
                        `script should spawn when using threads. Default: 3`
  `-wiki WIKIPEDIA, --wikipedia WIKIPEDIA`
                        `Get tracks details from Wikipedia: URL of a`
                        `Wikipedia's page with an album track list table.`
  `-amz AMAZON, --amazon AMAZON`
                        `Get tracks details from Amazon: URL of the Amazon's`
                        `page of the album.`