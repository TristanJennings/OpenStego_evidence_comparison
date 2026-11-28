Image Steganography Investigation: What Does OpenStego Leave Behind?

For evidence I decided to make my own and using a picture that I found, the evidence is useful as I have been wanting a way to store things like passwords without having them plain text or using password managers as they seem to often be compromised. So learning to hide files in pictures worked as a way to do a forensics investigation on finding images that had files in them but also to be able to make them for my own purposes

For the tools I used for this project I decided to go with OpenStego as it is a simple to use tool for creating simple steganography files, I also had to use things like powershell in order to compare the hashes for the two files for the investigation section as well as HxD for the hex code comparison for the investigation.

For the most part things worked as expected during this project. After creating the evidence the investigation was very interesting to go and find any difference I could between the two files. 
In terms of challenges I had originally chosen a jpg file for the cover image and that had not worked as well as using a png as the steganography file in OpenStego did not save as a jpg and any way to try and convert the file would would of possible corrupted the data that i was trying to hide making it useless so i went back and did it with PNG’s which OpenStego can save as making the project work much better.

Yes I would recommend these tools for both creating steganography files and comparing hashes and using HxD to investigate possible steganography files, as well I will likely use them in my own time outside of schools and projects. Although in a real situation I would not use openstego for anything that could be really investigated as after the project I've realised that it does leave behind signs so on a device with access to multiple people may not be as good.

original image credit: Courtesy Visit Phoenix/dspaz.com 

Process:

For the tool I'm using I decided to use OpenStego for the file hiding as it seemed simple to use. 

I created what's going to be used as the password for the file and saved it as a .txt file
<img width="1196" height="769" alt="Step 3 Image" src="https://github.com/user-attachments/assets/c444171b-86b3-4945-9c38-13660a59aa53" /> 

For the cover image I chose something that had a lot of noise and different colors to make it harder to see any changes made to the file. I also made sure the original image was a png so that it would be the same file type as the output as OpenStego outputs png files
<img width="1201" height="780" alt="Step 5 Image" src="https://github.com/user-attachments/assets/7312e12f-06dd-40b5-8156-5df3c4416e57" />

Both the .txt file and the cover image were put into an “originals” file so they could be separated from the output files that will be created later on for comparison.

I input the message file and the cover file into OpenStego and chose the output. I also added an encrypted password so it would be harder to extract the file.
<img width="1201" height="749" alt="Step 8 Image" src="https://github.com/user-attachments/assets/328315fd-eef4-4b5d-b697-c453be965035" />

After getting the outputted file with the message i opened both of them so that i could compare any differences and was unable to find any
<img width="1201" height="389" alt="Step 10 Image" src="https://github.com/user-attachments/assets/d4cf3cf5-73d5-44a0-89f9-2c5c7a082442" />

I decided to verify that it would give the same message by extracting the data in OpenStego; it then recreated the original secret.txt now in the “new” folder.
<img width="1204" height="743" alt="Step 12 Image" src="https://github.com/user-attachments/assets/482b910d-240a-47af-a60c-80e5c1d8ffc2" />

Now that the files had been created I wanted to do an investigation on the two files to see what tells there were between them to see what would be available to figure out what was in the new file.

Going through properties the big difference was the file size of the two files which is the initial tell that the new file might have something hidden inside it. The original is 1.26MB while the new file is 1.65MB even though both contain the same dimensions and resolution

The other noticeable difference was that the hashes were different for both files giving away the the new file had been altered
<img width="1203" height="597" alt="Step 16 Image" src="https://github.com/user-attachments/assets/544bf73b-7e73-44f6-bc80-89fd153c09d3" />

I also checked to make sure that the new Stego file had been properly saved as a png so I compared both the original and the new files hex code in HxD to ensure they had the same header. Both files started with 89 50 4E 47 which is the correct header for PNG files.
<img width="1205" height="616" alt="Step 18-19 Image" src="https://github.com/user-attachments/assets/44f13d9b-19c9-4a3d-baf7-ac2955957938" />


| Check | Original | Stego | Revealed something? |
|-------|----------|-------|---------------------|
| Visual | Looks identical | Looks identical | No |
| File size | 1.26 MB | 1.65 MB | Yes |
| SHA-256 | CEB8920... | B2B4F85... | Only that they differ |
| PNG header | 89 50 4E 47 | 89 50 4E 47 | No |

