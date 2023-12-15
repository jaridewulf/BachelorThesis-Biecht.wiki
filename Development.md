# Tech Research
## Tech Analysis
To check what is possible with rotary phones and microcontrollers I went to look at [Instructables](https://www.instructables.com/), a website a friend of mine once posted his project on. Once here I saw two projects that looked interesting to me.
### Raspberry Pi in Rotary Phone
For [this project](https://www.instructables.com/Raspberry-Pi-in-Rotary-Phone/) someone created a robust MP3 player for their daughter. The replaced the pre-existing speakers with new ones using the original twirly cord. This showed that the original elements could remain. Also explained here is that the hook and rotary are just switches meaning that these switches can be hooked up to a GPIO pin. A resistor of 10k ohm is used.

### Restoring a 19th-century telephone with Raspberry Pi
[This project](https://www.raspberrypi.com/news/restoring-a-19th-century-telephone-with-raspberry-pi/) showed me that it's possible with even older phones using the same principles of the Raspberry Pi in Rotary phone project.

## Tech Stack (Rotary Phone)
### Options
| **Criteria**            | **Raspberry Pi**                      | **Arduino**                            |
|-------------------------|---------------------------------------|----------------------------------------|
| **Processing Power**    | **_More powerful processor_**         | Limited processing Power               |
| **Connectivity**        | **_Built in networking capabilties_** | Limited networking cpabilities         |
| **Audio Processing**    | **_Supports audio input/output_**     | Limited audio capabilities             |
| **Display Output**      | **_Can easily connect to a display_** | Limited display capabilities           |
| **Power consumption**   | Tends to consume more power           | **_Low power consumption_**            |
| **Cost**                | Generally more expensive              | **_Generally more cost-effective_**    |
| **Complexity**          | May introduce unnecessary complexity  | **_Simpler and more straightforward_** |
| **Real-time operation** | **_Suitable for real-time control_**  | **_Provides real-time operation_**     |

### Motivated Tech Stack
#### Microcontroller
**Raspberry Pi (60 to 70 euros)**
* Processing power
* Handle a variety of tasks
* Suitable for more complex applications, including processing data and managing user interactions
#### Backend
**Node.js (AWS 10 to 20 euros per month)**
* Lightweight
* AWS hosting
   * Scalability
   * Reliability
#### Frontend Interface (audio files/complaints)
**React.js**
* Pre-existing knowledge of react
* Larger community
#### Audio files
* S3 Buckets (0.02 cents/GB of data):
* Scalability
* Durability
* Cost-effectiveness
> Pay-as-you-go pricing model
#### Audio Processing
**Python with Audio Libraries**
* Simple tasks
* Rotary dial and audio in one program
#### Feedback Visualization
**React.js**
* Pre-existing knowledge of react
* Larger community
**Beamer (400 to 4000 euro)**
* On bigger surfaces than a normal screen
**Raspberry Pi (60 to 70 euros)**
* Display output
* Processing power
* Can easily interact with website and beam

### Cost Estimate
#### One-time purchase **€1040**
* x2 €70 raspberry pi
* x1 €40 rotary telephone
* x1 €800 beamer
* €10-20 Cables and soldering etc.
* €20 Paint and other items
* €20 Pedestal

#### Monthly **€21**
* €1 AWS per phone
* €20 AWS Hosting

# Used tech
## Front-end
### Projection
React was chosen as a framework to help with my front-end. I've used React in plenty of projects and like how I can easily style components in it. You can put the styling, logic, and rendering all in one place. It also has a huge community meaning it's easy to find people who have had the same problem as you. Since data will be constantly updated it's also needed to trigger a re-render without re-loading the whole page, which can be done using react.

### Blobs
I tried some packages for my blobs to help me display my data points and make them curve. I took inspiration from [Blobmaker](https://www.blobmaker.app/). They used D3 radar charts (also known as spider charts). To integrate this into my app I went and looked at some packages I came across chart.js. I tried to implement this but I wasn't able to change my tension.

Then I came across [react-svg-curve](https://github.com/pomber/react-svg-curve) which made me able to easily change the tension points. This way I could display how positive or negative the feedback is. More tense means more negative.

## Back-end
### [AWS S3](https://aws.amazon.com/s3/)
To save my audio files I went to look at AWS and their S3 buckets. The pay-as-you-go pricing model means that you won't be paying too much. Setting it up is fairly easy, especially when using Terraform, which makes it a great choice for my project. I've had a pre-existing knowledge of AWS S3 buckets since I used it for one of my Devine courses (integration 4). 

### [Node.js](https://nodejs.org/)
I built my API using Node.js, [Express.js](https://expressjs.com/), and [Prisma](https://www.prisma.io/). Node.js handled server-side code, [Express.js](https://expressjs.com/) managed web requests, and [Prisma](https://www.prisma.io/) simplified database interactions. Together, they made the development process straightforward and manageable.

### [Docker](https://www.docker.com/)
Docker allows me to package my entire application and its dependencies into a container, ensuring consistent behavior across different environments. It provides a consistent development environment. This also means the client won't have to set up a whole new environment when switching hosts but simply run `docker compose up`.

### [Hetzner](https://www.hetzner.com/)
The deployment of the Docker container (including the Node.js server) was then done on Hetzner. Hosting a server here with 2GB of RAM and 20GB of data storage costs only €3.98. It will take some time till the 20GB is full since the Hetzener server only stores objects with links to the sound files which are hosted on AWS S3 buckets.

## Infrastructure
### [Terraform](https://www.terraform.io/)
_Terraform is an infrastructure as code tool that enables you to safely and predictably provision and manage infrastructure in any cloud._ To set up my S3 buckets I've used Terraform, in hindsight this might have been overkill for my project. But it's still a useful skill to understand.

## Raspberry Pi
### OS
I am currently using Raspberry Pi Imager because the client would like to add a display later on in the process. I've set up SSH keys during the installation which means I don't need to currently hook up a display to it and provide input and read output over the network.

### GPIO pins
To hook up different components to my Raspberry Pi I've used the rotary dial which consists of 4 wires. Two ground wires, a wire (red) to check if the dial is counting, and a wire (orange) to check how many pulses have passed.

Also seen in the picture is a green wire and a gray one, the gray one is connected to ground and the green one connects to pin 26. This is a button connected to a mechanism in the telephone to check if the horn is laid upon the telephone.

I've also tried to hook up the original horn to the telephone but the components were faulty. This resulted in me buying an aux handheld telephone horn which I then connected to my Raspberry Pi.

![IMG_4788](https://github.com/jaridewulf/BachelorThesis-Biecht/assets/72047328/957fa5e1-7235-43ca-8af2-073badc3bd92)

### Phone horn
Since the original horn of the rotary phone was no longer working, I've opted to buy an [aux-powered phone horn](https://www.amazon.nl/dp/B0C4G3CFTM/ref=pe_28126711_487102941_TE_SCE_dp_1). For this the progress to test the phone horn was easier; as simple as plugging the aux in. Sadly, this means I've wasted some time trying to get the old phone to work and soldering the cables. This process also taught me that soldering tiny cables is extremely difficult.

### Python
The Raspberry Pi uses Python. It has an easy implementation to read the GPIO pins of the rotary dial I used. Python itself uses more packages to convert the pin data to usable, readable data. The package I've opted to use is [gpiozero](https://gpiozero.readthedocs.io/en/latest/) which works perfectly with the Raspberry Pi 4. At first, I was using a Raspberry Pi 5 but this had problems with running gpiozero in a virtual environment.

The packages run inside a virtual environment. This means the packages don't have to be installed systemwide. By providing a bash command (envrun.sh) with my phone folder the user doesn't have to set up the environment manually, install the packages, and run the program.

The packages I've used are pygame, scipy, sounddevice, pydub, gpiozero, boto3 and botocore.