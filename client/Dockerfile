FROM node:16-alpine as build-stage 
# 'node:18-alpine' base image use ki hai kyunke ye light-weight hai
WORKDIR /app 
# Container ke andar '/app' folder ko working directory banaya
COPY package*.json ./ 
# Pehle 'package.json' copy ki taake dependencies install ho saken
RUN npm install 
# Saari zaroori libraries install ki ja rahi hain
COPY . . 
# Poora source code container mein copy kiya
# Ye line add karein jo OpenSSL ka purana mode on kar degi
#ENV NODE_OPTIONS=--openssl-legacy-provider
RUN npm run build 
# Production-ready code (static files) generate kiya  


# Stage 2: Production Stage (Sirf static files ko Nginx par chalayenge)
FROM nginx:stable-alpine 
# Nginx ki light image use ki jo HTML/JS serve karne mein best hai
COPY --from=build-stage /app/build /usr/share/nginx/html 
# Stage 1 se 'build' folder utha kar Nginx ke default folder mein dal diya
COPY default.conf /etc/nginx/conf.d/default.conf 
# Custom Nginx config file copy ki (taake /login 404 error na de)
EXPOSE 80 
# Container ko port 80 par open kiya
CMD ["nginx", "-g", "daemon off;"] 
# Nginx ko foreground mein chalane ki command
