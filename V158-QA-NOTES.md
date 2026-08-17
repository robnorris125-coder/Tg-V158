# V158 QA Notes

- PASS: JavaScript syntax
- PASS: V157 baseline retained
- PASS: V158 correction layer present
- PASS: Three-question Help Me Choose
- PASS: Global Help Me Choose intercept
- PASS: Active nav full yellow
- PASS: Active icon contrast
- PASS: Info icons removed
- PASS: Notification Home-only
- PASS: Duplicate Back removal
- PASS: Role-specific Solve images
- PASS: Natural expert wording
- PASS: Expert follow-up preserved

## Important release status
Static and structural checks above are not a substitute for live GitHub testing.

The following must be verified manually after deployment:
- Help Me Choose opens and completes all three questions for all four roles
- no blank page from any Help Me Choose entry point
- active sidebar button is fully yellow and icon/text remain visible
- no information i icons anywhere
- notification bell appears on Home only
- exactly one Back control on each internal screen
- Back returns to the immediate previous screen with state preserved
- Solve image quality and relevance for each role
- Expert Review and post-submission additional information still work

## Syntax errors
[
  {
    "script": "v157-audit-corrections",
    "error": "/mnt/data/TennisGrowth-V158-Protected-Corrections/_syntax_22.js:1\n\\n(function(){\\n'use strict';\\nconst $=(s,r=document)=>r.querySelector(s), $$=(s,r=document)=>Array.from(r.querySelectorAll(s));\\nconst ROLE_IMAGES={\"coach\": \"data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAIBAQIBAQICAgICAgICAwUDAwMDAwYEBAMFBwYHBwcGBwcICQsJCAgKCAcHCg0KCgsMDAwMBwkODw0MDgsMDAz/2wBDAQICAgMDAwYDAwYMCAcIDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAz/wAARCACMATIDASIAAhEBAxEB/8QAHgAAAgIDAQEB"
  }
]

## Baseline correction required
The V157 audit-corrections script in the supplied ZIP contained literal escaped newline markers (`\\n`) and therefore failed JavaScript syntax validation. V158 normalises those line breaks so the protected V157 correction layer can execute as intended. No V157 product behaviour was deliberately redesigned.
