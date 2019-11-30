For Transmission, when moving torrent data to a new slot, you can copy the metadata folder to the new slot along with the torrent data. If you don't know where the Transmission metadata is on your old slot you should be able to find it using "find ~ -type d -name resume". The Transmission profile folder should look something like this inside:
```
[.../config] ls -1
blocklists
dht.dat
resume
settings.json
stats.json
torrents
``` 
You want to bring the "torrents" and "resume" sub-folders from your old slot to your new one.

The possible difficulty is that the full path name of your home folder will appear in the metadata files of the "resume" sub-folder as the location of the torrent data. And this may change from one slot to another.

The metadata files containing the home folder path are "bencoded", like torrent metadata files. All strings have a length right in front of them. They are not just in quotes in the usual way. So when you change a string's length you have to adjust that length value too. And this length will be different for each string. And we typically have to edit hundreds of metadata files at once.

I wrote something a while back to help with moving data from one slot (or provider) to another when the home folder name changes.  What I wrote was for making a mass change to the home folder name. Here is what I wrote:

https://github.com/tool-maker/bencode-pretty

I am afraid it requires some facility with using the Linux command line and compiling from source. So this may not be helpful to some. And the example there is for rtorrent. But see below for using a pre-built version with Transmission.

The Transmission metadata files that need to be changed are the "\*.resume" files in the "resume" subfolder. That is the only place the home folder name appears. So where the rtorrent example modified "\*.rtorrent" files (that example was for a Feral default rtorrent setup), you instead process the "\*.resume" files in the Transmission "resume" folder.

I did a static build for this:

https://github.com/tool-maker/bencode-pretty/releases

Here are some commands to look at how to use this with Transmission:
```
# cd or pushd to some folder where you want to do this

wget https://github.com/tool-maker/bencode-pretty/releases/download/linux.2017.12.26/bencode-pretty.linux.2017.12.26.tar.gz
ls -l

tar xvf bencode-pretty.linux.2017.12.26.tar.gz
ls -l

pushd bencode-pretty
ls -l

# if this finds more than one folder, choose one to use
#   with many_prettiest.sh below

find ~ -type d -name resume

#rm many_resume.txt

bash bencode_many_prettiest.sh `find ~ -type d -name resume` | tee many_resume.txt
ls -l

less -S many_resume.txt

# edit the torrent data path in many_resume.txt
# maybe download to home PC then re-upload?

#rm -r resume_new
mkdir resume_new
ls -l
pushd resume_new

bash ../many_resume.txt
ls -l

popd
ls -l

# resume_new is your replacement for the Transmission "Resume" folder

popd
```
