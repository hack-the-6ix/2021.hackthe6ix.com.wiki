https://www.figma.com/file/JuglPkGI7p5QKcdBCj4hPR/Design-Handoff?node-id=0%3A1

## Components

### Card
 - Has 3 elevations

![image](https://user-images.githubusercontent.com/23289083/113458488-687e5800-93e0-11eb-95e4-c095e9a3b2ea.png)
![image](https://user-images.githubusercontent.com/23289083/113458493-6caa7580-93e0-11eb-9575-af93840831be.png)
![image](https://user-images.githubusercontent.com/23289083/113458500-716f2980-93e0-11eb-87d6-147456721075.png)

 - 2 positions (top, bottom)
![image](https://user-images.githubusercontent.com/23289083/113458506-77650a80-93e0-11eb-8a04-9d984145ea4c.png)
![image](https://user-images.githubusercontent.com/23289083/113458510-7a5ffb00-93e0-11eb-970f-85a7c3fdb385.png)

 - "shadow" color can be prop, set the default to be based on the design (pink or secondary)

### Window Header
  - Two sizes
   
![image](https://user-images.githubusercontent.com/23289083/113457836-d7f34800-93de-11eb-8c15-8e6894fef702.png)
![image](https://user-images.githubusercontent.com/23289083/113459533-d37d5e00-93e3-11eb-9b5e-43e7718cad7d.png)

 - Takes background color,
 - Can have a heading which is absolutely centered (css grid is the best approach from my experience)

![image](https://user-images.githubusercontent.com/23289083/113458339-fefe4980-93df-11eb-88ce-5512161831c8.png)


### Custom Theme toggle
 - It is what it is
 - Only background and text in certain areas
 - Add css flags to enable the toggle

### Courisel
 - Create a mixin for generic?

### Accordion
 - It is what it is
 
## Sections

### Why get involved

 - Perhaps look into horizontal scroll with snapping (https://css-tricks.com/practical-css-scroll-snapping/)
 - This should give us a good native experience on phone and desktop

### Past keynotes

 - Set the height based on the content, image is absolute and hidden behind the content.
  - Use css grid to ensure height of the largest - overflow hidden + translation for the magic (with js to have a dynamic translation distance, watch for resize)
  
 
 ## Stuff
 
 ### Gradient
 
  - Having blue area wrapped in a parent, have it change depending on scroll percentage?

![image](https://user-images.githubusercontent.com/23289083/113459552-e5f79780-93e3-11eb-8f2e-f3aa5a7cb967.png)
![image](https://user-images.githubusercontent.com/23289083/113459572-f14ac300-93e3-11eb-99e0-a9e4fd5fb8f3.png)
![image](https://user-images.githubusercontent.com/23289083/113459593-00317580-93e4-11eb-97e1-b20792883153.png)

### The line

 - Have two refs as anchors, then generate line from there? (seems like the most "responsive friendly")

![image](https://user-images.githubusercontent.com/23289083/113459635-13dcdc00-93e4-11eb-8820-257d701e8df5.png)
