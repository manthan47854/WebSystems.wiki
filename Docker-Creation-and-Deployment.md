1. Create Dockerfile:
```

# Use an official nginx image as the base image
FROM nginx:alpine

# Set the working directory inside the container
WORKDIR /usr/share/nginx/html

# Copy your HTML, CSS, and JS files into the container
COPY . .

# Expose port 80
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```
2. Build Docker Image :
`docker build -t mpatel129/project1`
<img width="1470" alt="Screenshot 2024-10-09 at 9 52 28 PM" src="https://github.com/user-attachments/assets/85fd4435-d381-451e-aadd-df01529c467f">

3.Push the created Image to Dockerhub :
`docker push -t mpatel129/project1`
<img width="1470" alt="Screenshot 2024-10-09 at 9 53 57 PM" src="https://github.com/user-attachments/assets/a63fd9c4-3efa-4a72-a354-9640e5842c34">
