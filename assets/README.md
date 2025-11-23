# Resume/CV File

Place your resume/CV file in this folder with the name: `John-Doe-Resume.pdf`

## File Requirements:

- **Format**: PDF (preferred) or DOC/DOCX
- **Name**: Keep the naming convention: `FirstName-LastName-Resume.pdf`
- **Size**: Under 5MB for fast download
- **Content**: Should include:
  - Contact information
  - Professional summary
  - Work experience
  - Education
  - Skills and technologies
  - Projects and achievements
  - Certifications (if any)

## Download Button:

The download button in the resume section will automatically download the file when users click it. Make sure to:

1. Replace the filename in the HTML if you change the name
2. Test the download functionality after adding your resume
3. Ensure the file path is correct

## File Location:

The current HTML expects the file at: `assets/John-Doe-Resume.pdf`

If you want to change the filename, update the href attribute in the resume section of index.html:

```html
<a href="assets/Your-Resume-Name.pdf" download="Your-Resume-Name.pdf" class="btn btn-primary">
```

## Privacy Note:

Remember that this file will be publicly accessible on your website, so only include information you're comfortable sharing publicly.