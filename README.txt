RESPONSIVE DESIGN WEEK 4 FINAL PROJECT

Project: Vietnam Travel Gallery

Files:
- index.html
- style.css
- images/ (6 replacement SVG images)
- README.txt

Requirements implemented:
1. All starter images replaced with six local images.
2. Every image has meaningful alt text.
3. Paragraph content was replaced.
4. Mobile-first layout: one-column CSS Grid with 10px row/column gap.
5. Tablet media query starts at 772px:
   - two-column grid
   - figures become circular with border-radius: 50%
   - last figure spans both columns
6. Large-screen media query starts at 992px:
   - every third figure spans both columns
   - all figure border-radius removed
   - no max-width media query is used
7. prefers-reduced-motion removes smooth scrolling.
8. prefers-color-scheme: dark changes figure background, text, and border colors.
9. Dark-mode colors are chosen for strong contrast.
10. Media queries are ordered: reduced motion, dark mode, tablet, large screen.

IMPORTANT:
The large-screen media query contains max-width on the .grid container only.
There is NO max-width media query.

Testing:
- Open index.html in a browser.
- Test mobile, tablet (772px+), and large screen (992px+).
- Test dark mode using system/browser color preferences.
- Test reduced motion using the operating system accessibility setting.
- Run the finished site through W3C and WAVE before submitting.
- Host the project and submit the hosted link.
