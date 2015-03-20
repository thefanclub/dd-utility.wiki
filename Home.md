<p><strong>There are several tools available to copy and install IMG files to SD Memory Cards, but I was looking for something that could easily backup and restore disk image files for my Raspberry Pi.</strong></p>
<p>I also wanted a program that could write compressed IMG files directly to the memory card without the need to decompress the image files first. <strong>dd</strong> the command line utility has been my default choice for years, but lacked a GUI that fit my requirements and so I decided to write my own - that is how dd Utility came to be.</p>
<h2>
	Features</h2>
<ul>
	<li>
		Write IMG files to memory cards and hard drives.</li>
	<li>
		Backup and Restore IMG files to memory cards and hard drives.</li>
	<li>
		Install and Restore compressed disk image files on the fly. Supported file formats: IMG, Zip, GZip and XZ.</li>
	<li>
		Backup and compress disk image files on the fly in ZIP format to significantly reduce the file size of backups.</li>
<li>Drag and Drop Backup and Restore. (OS X only)</li>
	<li>
		Ideal for flashing IMG files to SD Cards for use with Raspberry Pi, Arduino, &nbsp;BeagleBoard and other ARM boards.</li>

</ul>
<h2>Requirements</h2>
- Linux and Mac OS X supported.

<h2>Technical</h2>
- Written in Bash and a bit of Applescript for dialogs for the Mac OS X version.
- OS X version packaged with 
[Platypus](http://sveinbjorn.org/platypus) 
- Debian/Ubuntu version packaged with 
[Debreate](http://debreate.sourceforge.net)
- Source Code
[Ubuntu / Linux](https://github.com/thefanclub/dd-utility/blob/master/source/ddutility.sh) and 
 [Mac OS X](https://github.com/thefanclub/dd-utility/blob/master/source/ddutility-mac.sh)

<h2>Instructions</h2>
- For 
[Ubuntu / Linux](https://github.com/thefanclub/dd-utility/wiki/Instructions-Ubuntu-Linux)
- For 
[Mac OS X](https://github.com/thefanclub/dd-utility/wiki/Instructions-Mac-OSX)

