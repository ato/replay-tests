ALL := blue.png blue.swf blue.swf blue-svq1.mov blue-rv20.rm blue.webm

.PHONY: all clean
all: $(ALL)

clean:
	rm -f $(ALL)

blue.png:
	magick -size 100x100 xc:"#0000ff" $@

blue.swf: blue.png
	png2swf -o $@ $<

blue.webm: blue.png
	ffmpeg -loglevel warning -loop 1 -i $< -t 5 -c:v libvpx $@

blue-svq1.mov: blue.png
	ffmpeg -loglevel warning -loop 1 -i $< -t 5 -c:v svq1 -q:v 5 -pix_fmt yuv410p $@

blue-rv20.rm: blue.png
	ffmpeg -loglevel warning -loop 1 -i $< -t 5 -r 15 -c:v rv20 -b:v 300k -s 100x100 $@
