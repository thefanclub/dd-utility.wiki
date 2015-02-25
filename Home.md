<p><strong>There are several tools available to copy and install IMG files to SD Memory Cards, but I was looking for something that could easily backup and restore disk image files for my Raspberry Pi with Mac OS X. </strong></p>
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
	<li>
		Ideal for flashing IMG files to SD Cards for use with Raspberry Pi, Arduino, &nbsp;BeagleBoard and other ARM boards.</li>
	<li>
		Mac Retina displays supported.</li>
</ul>
<p>&nbsp;</p>
<h2>
	Installation</h2>
<ul>
	<li>
		Download <strong>dd&nbsp;Utility</strong> DMG file.</li>
	<li>
		Double click on the DMG file to open and drag the&nbsp;<strong>dd Utility</strong> icon to the Applications folder as shown below. &nbsp;</li>
	<li>
		Select<strong> dd Utility</strong> from your Applications folder to start.</li>
</ul>
		![](https://github.com/thefanclub/dd-utility/blob/master/images/howto/ddUtility-00000.png)
<h2>
	Restore or write IMG files to memory card or hard drive</h2>
<ul>
	<li>
		Start dd Utility from your Applications Folder.</li>
	<li>
		Select <strong>Restore</strong></li>
</ul>
<p class="rtecenter"><img alt="" src="https://github.com/thefanclub/dd-utility/blob/master/images/howto/ddUtility-00000.png" /></p>
![](https://github.com/thefanclub/dd-utility/blob/master/images/ddUtility-00000.png)
<ul>
	<li>
		Select the IMG file you would like to restore/write to your memory card or disk. Supported file formats include .img, .zip, .gz and .xz</li>
</ul>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00002.png" /></p>
<ul>
	<li>
		Make sure your memory card is inserted in your card reader and select it from the next screen. No need to format the card.</li>
</ul>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00007.png" /></p>
<ul>
	<li>
		Confirm the settings and click Start to begin the process of writing the image file to the memory card.</li>
	<li>
		<strong>NOTE</strong>: All data on the memory card will be overwritten and replaced by the image file data.</li>
</ul>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00003.png" /></p>
<ul>
	<li>
		You will be asked to enter your password to start the process. You will need administrator rights to write the image file to the memory card.</li>
	<li>
		dd Utility uses OS X Keychain authentication and does not have access to your password once entered.&nbsp;</li>
</ul>
<p class="rtecenter"><br />
	<img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00004.png" /></p>
<ul>
	<li>
		Once the process has started, it can take minutes to hours depending on the size of the image files, the speed of the memory card and compression used.</li>
	<li>
		Be patient and wait for the process to complete.&nbsp;</li>
	<li>
		The Gear icon in the taskbar will indicate that the process is busy working.&nbsp;</li>
	<li>
		The progress will stay at 0% until the process in complete. This is due to a bug that is still to be resolved.</li>
</ul>
<p>&nbsp;</p>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00008.png" /></p>
<ul>
	<li>
		If all went well you should see:</li>
</ul>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00005.png" /></p>
<hr />
<h2>
	Backup Memory Card to IMG file</h2>
<ul>
	<li>
		Start dd Utility from your Applications Folder.</li>
	<li>
		Select <strong>Backup</strong></li>
</ul>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00001.png" /></p>
<ul>
	<li>
		Make sure your memory card is inserted in your card reader and select it from the next screen. No need to format the card.</li>
</ul>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00007.png" /></p>
<ul>
	<li>
		Next select the Backup folder location.</li>
</ul>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00009.png" /></p>
<ul>
	<li>
		Enter the filename of you backup. You do not need to specify a path or extention for the file.</li>
</ul>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00010.png" /></p>
<ul>
	<li>
		You then have the option to select to compress the backup on the fly. This option will take a bit longer to complete, but the file size will be greatly reduced.</li>
</ul>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00011.png" /></p>
<ul>
	<li>
		Next confirm the backup settings and click Start.</li>
</ul>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00012.png" /></p>
<ul>
	<li>
		You will be asked to enter your password to start the process. You will need administrator rights to write the image file to the memory card.</li>
	<li>
		dd Utility uses OS X Keychain authentication and does not have access to your password once entered.&nbsp;</li>
</ul>
<p class="rtecenter"><br />
	<img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00004.png" /></p>
<ul>
	<li>
		Once the process has started, it can take minutes to hours depending on the size of the image files, the speed of the memory card and compression used.</li>
	<li>
		Be patient and wait for the process to complete.&nbsp;</li>
	<li>
		The Gear icon in the taskbar will indicate that the process is busy working.&nbsp;</li>
	<li>
		The progress will stay at 0% until the process in complete. This is due to a bug that is still to be resolved.</li>
</ul>
<p>&nbsp;</p>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00008.png" /></p>
<p class="rtecenter">&nbsp;</p>
<ul>
	<li>
		If all went well you should see:</li>
</ul>
<p><br />
	&nbsp;</p>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00016.png" /></p>
<p class="rtecenter"><img alt="" src="https://www.thefanclub.co.za/sites/default/files/images/ddUtility-00013.png" /></p>