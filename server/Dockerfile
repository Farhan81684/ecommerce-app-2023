FROM node:18-alpine 
# Base image for Node.js 
WORKDIR /usr/src/app 
# Working directory set ki  
COPY package*.json ./ 
# Dependency list copy ki  
RUN npm install 
# Libraries install ki (backend logic ke liye)  
COPY . . 
# Poora backend code copy kiya  
EXPOSE 8800 
# Backend jis port par listen karega 
CMD ["npm", "start"] 
# App ko start karne ki command    
