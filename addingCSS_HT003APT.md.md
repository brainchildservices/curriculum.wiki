### Slide 1

# CSS Images

## Rounded Images

Use the `border-radius` property to create rounded images:

Examples:-

     img {
       border-radius: 8px;
     }

Output

![image](https://user-images.githubusercontent.com/67912894/123598342-0633c880-d812-11eb-8cf9-27ad5c35f35f.png)

Examples:-

     img {
       border-radius: 50%;
     }

Output

![image](https://user-images.githubusercontent.com/67912894/123598387-12b82100-d812-11eb-945d-d2d14d7b7f7a.png)

#

Try to display examples as shown below

![image](https://user-images.githubusercontent.com/67912894/123598599-53b03580-d812-11eb-9c72-fd92948fdbb6.png)

### Slide 2

# Thumbnail Images

Use the `border` property to create thumbnail images.

     img {
       border: 1px solid #ddd;
       border-radius: 4px;
       padding: 5px;
       width: 150px;
     }

     <img src="paris.jpg" alt="Paris">

Output

![image](https://user-images.githubusercontent.com/67912894/123599049-c7ead900-d812-11eb-8480-71a813343814.png)

     img {
       border: 1px solid #ddd;
       border-radius: 4px;
       padding: 5px;
       width: 150px;
     }

     img:hover {
       box-shadow: 0 0 2px 1px rgba(0, 140, 186, 0.5);
     }

     <a href="paris.jpg">
       <img src="paris.jpg" alt="Paris">
     </a>

Output

![image](https://user-images.githubusercontent.com/67912894/123599164-f072d300-d812-11eb-92de-1e58802a1f55.png)

#
Add These CSS properties to your HT003APT task
1. create a darkgray border around your image.
2. add lightblue background color to your description.
3. change the description font family to monospace.
4. 
5. 