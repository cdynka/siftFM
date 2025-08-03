#base image for the Dockerfile
FROM node:19.5.0-alpine
# set the working directory in the container - like cd
WORKDIR /app
# copy the package.json and package-lock.json files to the working directory
COPY package*.json ./
# install the dependencies
RUN npm install
# copy the rest of the application code to the working directory
COPY . .
# Set port var
ENV PORT=3000
# expose the port the app runs on - lets comp see it
EXPOSE 3000

#run is buildd, CMD is run on start
CMD ["npm", "start"]

# docker build -t (t is name) siftFM (path to dockerfile) .
#####
# sudo docker build -t sift .
# sudo docker run -p 3000:3000 sift
