
# Introduction 
Broadly speaking, there are two types of traditional crimes, impulsive and premeditated (Barratt & Felthous, 2003). Stealing a bicycle that was left unlocked outside someone’s house is generally  an impulsive crime, while robbing a bank is generally a premeditated crime. To stop these crimes from happening, different measures need to be taken. A bicycle lock can stop an impulsive thief while a whole system of cameras, guards, and locks is required to discourage the bank thief and even then, the security may a0ct as a challenge more than a real deterrent. Cybercrime is the digital or virtual equivalent of traditional crime in the physical world. The major difference is that all cybercrimes are premeditated to an extent, requiring the criminal to be on a computer and looking for analogous unlocked bicycles or sleeping security guards. The heavily monitored and logged digital environment presents an opportunity for security researchers to study criminal behavior and draw conclusions. An American diamond thief might avoid stealing from American museums because he will be prosecuted in the United States if caught, but might target the Russian Diamond Fund because the United States doesn’t extradite to Russia. By presenting a target that is apparently associated with a specific country by virtue of the language used in a warning banner, we can possibly narrow down the identity of attackers to those who would want to harm targets in that specific language population. 

# Literature review/Background
Cybercrime is a nebulous term that for the purposes of this paper we will be understanding as any unlawful or criminal act that is committed exclusively with or with the necessary use of a computer or electronic device to exploit a computer or computer network (Gordon & Ford, 2006). In many ways, cybercrime is comparable to traditional crime and thus the study of cybercrime can build on the foundational understanding of traditional criminology. 
A 1960s criminal typology broadly categorized offenders and their motivations in to prosocial, those who committed murder for a perceived good reason, antisocial, those who commit crimes because it is part of their identity, pseudosocial, those who commit crimes for financial gain and ego, and asocial, those who commit crimes without a clear motive or reason (Schrag, 1961). A more recent comprehensive review of typologies of cyber criminals and non-criminals who studied cyber security identified 13 hacker archetypes (Chng et al., 2022). Most of the cybercriminal hacker archetypes' motivations overlap the traditional criminal typology. The most common cybercriminal motivations were financial, notoriety, and revenge. The FBI reports that the two most common traditional crimes in 2021 were larceny-theft and burglary (FBI Crime Data Explorer, n.d.). Precise statistics on cybercrime rates are hard to come by due to the ability of cybercriminals to mask their tracks and because cybercrimes are less likely to be reported because victims do not believe the criminals will be prosecuted (Graham et al., 2020).With all of these commonalities in mind, we can move forward to the prevention or deterrence of traditional crimes and how that knowledge can be transferred to cybercrimes.

Deterrence is a well studied and established method of preventing or minimizing crime. Putting up a fence so someone cannot get on your property is an old form of physical deterrence. Cognitive defense is a recently formalized term for how scholars have been thinking about deterrence for decades (Wasson, 2017). By identifying motivations and biases of an attacker, a defender can manipulate their presentation to affect the attackers perception. Biases toward accessibility, availability, representativeness, and other intuitive desires can be acted upon by the defender to present a more or less appealing target.

Gibb’s seminal study on deterrence primarily examined the threat and severity of punishment as a legal deterrent to homicide (1968). It was found that the potential for capital punishment, informally known as the death penalty, was not a considerably greater deterrent than long prison sentences. In a study of convicted burglars, the obvious presence of security measures or the indication of security measures with a sign were among the top reasons a potential criminal would not choose to burglar a house (Kuhns, 2012). 

A more effective form of deterrence therefore is not the punishment for getting caught, but increasing the perception of the criminal that they will be caught. To increase this perception, criminals must be notified that someone has put some thought into security to catch them. The cyber equivalent of a security system yard-sign or window sticker that would deter a traditional burglar is a message-of-the-day warning banner presented when a user, legitimate or otherwise, attempts to access a system via the secure shell. The foundational work for the efficacy of this method of deterrence had mixed findings (Maimon et al., 2013). In two studies using more than 500 computers, attackers were shown either a control computer without a warning banner or a treatment computer with a pre-generated warning banner. The presence of a warning banner tended to reduce the duration of trespassing incidents, but not the immediate termination or reduction in frequency of trespassing attempts.

It is here we wish to bring up the issue of the international nature of cybercrime. Whereas a burglar must be physically within your property and thus subject to local jurisdiction, a cybercriminal can be from anywhere in the world. This provides both challenges and opportunities for cognitive defense. Cybersecurity research firm Trustwave’s Spiderlabs blog did a deep dive of Russian ransomware-as-a-service REvil’s on the American managed service provider Kaseya (Mendrez, 2021). Analysis of the ransomware configuration file indicated that it would not attack systems with default languages from former USSR states and Syria, which currently has a considerable Russian military presence. From this choice to not go after a long list of countries, we understand that the presence of a language on a system can be used as a deterrence for at least some countries.

Message-of-the-day banner language variation as a deterrence is not a well studied field. One study was conducted in 2021 where researchers set up a honeypot infrastructure with three ssh servers each having a syntactically identical message in English, Russian, and Chinese to determine if banner warnings in primary threat actor languages would have appreciably different rates of deterrence or would avoid cause threat actors to avoid targets altogether (Sharevski & Jevitz). Attackers were allowed to attempt access to the system and shown a warning banner, but never gained access to the system. Authentication attempts primarily originated from China or the United States and most authentication attempts were made against the ssh server with the Russian warning banner.
Limits of current research

It is expected that Russia would be a major target of choice in 2021 because Russia was semi-actively engaged in the War in Donbas in 2021 and was assumed to be preparing for an invasion of Ukraine. This should be taken into account when considering Sharevski and Jevitz’s results indicating Russia as the receiver of the most unauthorized authentication attempts (2021).	

# Research Question(s) 
Drawing largely from the work of Maimon et al. on the use of warning banners as deterrence and Sharevski and Jevits’s work on message-of-the-day language variation there is an unexplored myriad of questions in this realm of cognitive defense’s deterrence effects for unauthorized access (2013;2021). Our research question seeks to determine if:
1) Are there discernable differences in the actions of threat actors depending on the language of a message-of-the-day warning banner on a compromised system?
2) Can the differences in actions on a system loosely associated with a certain language be consistently inversely correlated to known motivations of regional cybercriminals?
3) Will there be an increased or decreased number of authentication attempts against the ssh server with a Russian message-of-the-day warning banner?

## Hypothesis 
We believe that the actions taken by attackers will vary based on message-of-the-day banner language variation and this variation of actions will correlate to. Specifically, we believe that Russian cybercriminals will tend toward the installation of malware, while Chinese cybercriminals will tend toward network traversal in search of documents for IP theft. Because motivations of attackers often vary between on country of origin, such as Chinese attackers’ propensity for intellectual property theft, actions such as network enumeration, privilege escalation, will tend to group based on the attacker’s country of origin and correlate to message-of-the-day banner language variation (Burgess, 2022).

The ssh server with a Russian message-of-the-day warning banner will see increased authentication attempts.

## Contributions
The attribution of cyber crimes is among the most difficult tasks for security researchers (Goutam, 2015). The use of virtual private networks, compromised computers acting as an intermediary, and other forms of technical identity spoofing all contribute to this challenge. Determining cultural, linguistic, and sociological factors that correlate with certain attacker behaviors can supplement technical attribution. By using language variation as cognitive defense and related deterrence effects as a filtering mechanism, we hope to identify a method that will contribute to a framework for cybercrime attribution.

Sharevski and Jevits’s research took place six months before the Russian invasion of Ukraine (2021). This study is a continuation of their research in this regard and will examine one aspect of the consequences the invasion had on websites with a Russian language affiliation. 

# Dataset
We will collect the username and password of authentication attempts, IP addresses of remote users attempting authentication, and the commands executed after access is granted. Username and password authentication attempts are incidental data collection that can be analyzed to observe trends in use of dictionary attacks, brute force attacks, or rainbow tables. IP addresses will be used to attempt to identify the country of origin of the attack, but with an understanding that VPNs and other masking techniques make this unreliable. Commands executed will be used with the possible nationality identification to confirm or deny our hypothesis regarding differences between cybercriminal proclivities based on nationality or a sense of patriotism.

## Link research question and Honeypot-based experiment 
Deploying a Honeypot-based experiment is the only way we can investigate the research questions efficiently and produce credible results. Real world data of threat actors’ actions within any system is hard to obtain, not to mention that we require the systems to have banners in different languages.  Since low level interaction honeypots are easily set up and disposable, it would be much easier to obtain the dataset ourselves while still staying on the safe side. 

# Experiment Design
 
## Independent variables
The independent variable will be the language of a message-of-the-day warning banner on a compromised system. This helps answer the research questions because it is the variable which attackers will adjust their behavior to. Attacker behavior will be measured and used as data to answer the research question. 
## Define the levels of independent variables

There are four message-of-the-day language treatments as independent variables. These are: English, Vietnamese, Russian, and Chinese. English will be the control because it acts as the lingua franca of the digital world (Tarona, 2023). Most systems will have English as the default language, so we believe that the behavior of attackers trespassing on the system will be more typical. Next, we chose Vietnamese because Vietnam is not often thought of as a major player in international cyberwarfare, but is the host to at least one advanced persistent threat actor and the subject of many cyber attacks(Ang, 2022; Nguyen, 2023). Russian is chosen because of the previously mentioned tendency for Russian malware to avoid machines with Russian as the default language and because a number of  authentication attempts comparable to Sharevski and Jevitz will help validate our findings (2021). We further seek to confirm whether the high number of access attempts will result in active trespassing or if they are just jiggling the digital door handle. The last language is Chinese, which is also a popular system language. We’re using this variable to test a certain behavior of hackers originating from China, which is searching for documents for IP theft. 

# Define the dependent variable  
The dependent variable is the behavior of attackers during their connection to our honeypots. This is what our research paper seeks to measure and it is how we’ll answer the research questions.

# How is the dependent variable measured?
The dependent variable will be measured with current timestamp, attempts at authentication, what commands are executed during their connection, and geolocation of the attacker’s IP address. The current timestamp and location of the attacker’s IP address could tell us the country of origin of the attack. Attempts at authentication could indicate techniques that the attacker is using to get access. However, the commands executed will be the most important factor. This will tell us exactly what the attackers are trying to do (whether it’s installing malware or stealing documents) and help answer directly whether the languages in our banners play a role in deterring certain behaviors or not.

## The constants 
Level of Interaction 
The level of interaction is low, as we don’t want the attackers to have access to root, and they will only have limited access to different functionalities of the system.

## Point of entry 
The point of entry is through an SSH server connection with our assigned IP. 
#Honey? (Honey can be an independent variable) 
The honey will be system resources that attackers seek to utilize. In the case of Russian attackers, we expect the deployment of malware for cryptomining, infection as part of a botnet, or another utilization of processing power. We expect Chinese and Vietnamese attackers to conduct director traversal in search of files. 

# Vulnerability to let the attacker in (mechanism)
The vulnerability will be an ssh server that allows access after three failed attempts. Sharevski and Jevitz’s servers were set to allow up to ten authentication attempts before terminating the session, but saw most attackers only made 1 attempt on the English or Chinese honeypots and 3 on the Russian honeypot (2021). They believed this was an optimization method to prevent blacklisting from too many failed attempts. Partial replication of their results will provide a degree of validation of both experiments’ findings while also serving this experiment's purpose of examining the behavior of attackers after penetration is achieved. 

# LifeCycle 
The compromise phase will last 3 hours because we believe that it strikes a balance between not giving the attacker enough time to cause any damage while being long enough so that we have enough data on a single attacker to learn about their behavior. 

We will be able to detect the compromise by checking our authentication logs and judge whether our x-attempts “vulnerability” has been taken advantage of or not. We could also use a Man In The Middle to collect more information on authentication attempts and commands executed. If there is an increasing number of commands after the vulnerability has been exploited, we know that there’s an ongoing attack and an attacker. 

We are going to run a main script that will run all of the individual smaller scripts for each lifecycle per container. The smaller scripts include creating the container, checking for the compromise, extracting data, and destroying the honeypot. All of the main scripts will be running in parallel in the background. 

#Data Collection
We will be using a man-in-the-middle ssh server to log commands, keystrokes, timestamp, and output received by the attacker. Additional information will be obtained from checking the system logs of each honeypot with our scripts. These tools will help determine what commands the attacker is executing and possibly their country of origin. By extension, we will learn about their behavior towards machines with certain language banners

# Conclusion 
Our research question seeks to find if, and to what extent, message-of-the-day banner language variance deters the actions of unauthorized access to an ssh server. We believe that Russian cybercriminals will be less likely to install malware on a system with a Russian language message-of-the-day banner and Chinese cybercriminals will be less likely to perform network transversal on a system with a Chinese language message-of-the-day banner. We will be having honeypot containers with an x-attempts “vulnerability” which allows attackers to gain access after a x number of tries at authentication. From the start, we will be using a man-in-the-middle ssh server which logs timestamp, IP address, keystrokes, and authentication attempts by the attacker. All containers have a message-of-the-day banner with different languages and are managed with scripts that periodically check if its container is compromised. If so, we start a 3-hour countdown and record all the information above and extra data from container logs. Afterwards, we destroy the honeypot and start over for more data. 

# References 

Ang, B. (2022). Small States Learn Different Survival Lessons. The Cyber Defense Review, 7(1), 93-100.

Barratt, E. S., & Felthous, A. R. (2003). Impulsive versus premeditated aggression: Implications for mens rea decisions. Behavioral Sciences & the Law, 21(5), 619–630.[ https://doi.org/10.1002/bsl.555](https://doi.org/10.1002/bsl.555)

Chng, S., Lu, H. Y., Kumar, A., & Yau, D. (2022). Hacker types, motivations and strategies: A comprehensive framework. Computers in Human Behavior Reports, 5, 100167.[ https://doi.org/10.1016/j.chbr.2022.100167](https://doi.org/10.1016/j.chbr.2022.100167)

FBI Crime Data Explorer (n.d.) Federal Bureau of Investigation https://cde.ucr.cjis.gov/LATEST/webapp/#/pages/home

Gibbs, J. P. (March 1968). Crime, Punishment, and Deterrence. The Southwestern Social Science Quarterly 48, 4 (1968), 515–530. http://www.jstor.org/stable/42867909

Gordon, S., & Ford, R. (2006). On the definition and classification of cybercrime. Journal in Computer Virology, 2(1), 13–20.[ https://doi.org/10.1007/s11416-006-0015-z](https://doi.org/10.1007/s11416-006-0015-z)

Goutam, R. K. (2015). The Problem of Attribution in Cyber Security. International Journal of Computer Applications, 131(7), 34–36.[ https://doi.org/10.5120/ijca2015907386](https://doi.org/10.5120/ijca2015907386)

Graham, A., Kulig, T. C., & Cullen, F. T. (2020). Willingness to report crime to the police: Traditional crime, cybercrime, and procedural justice. Policing, 43(1), 1–16.[ https://doi.org/10.1108/PIJPSM-07-2019-0115](https://doi.org/10.1108/PIJPSM-07-2019-0115)

Kuhns, J. B. (2012). Understanding Decisions to Burglarize from the Offender’s Perspective.[ https://doi.org/10.13140/2.1.2664.4168](https://doi.org/10.13140/2.1.2664.4168)

Maimon, D., Alper, M., Sobesto, B., & Cukier, M. (2014). Restrictive deterrent effects of a warning banner in an attacked computer system. Criminology, 52(1), 33-59.

Mendrez, R. Kazymirskyi, N. (07 July, 2021). Diving Deeper Into the Kaseya VSA Attack: REvil Returns and Other Hackers Are Riding Their Coattails Spider Labs Blog. https://www.trustwave.com/en-us/resources/blogs/spiderlabs-blog/diving-deeper-into-the-kaseya-vsa-attack-revil-returns-and-other-hackers-are-riding-their-coattails/

Nguyen, T. N. (2023). A review of cyber crime. Journal of Social Review and Development, 2(1), Article 1.

Sharevski, F., & Jevitz, S. (2021). Message-of-the-Day (MOTD) Banner Language Variations as an Adaptive Honeypot Deterrent of Unauthorized Access. The 16th International Conference on Availability, Reliability and Security, 1–7.[ https://doi.org/10.1145/3465481.3470032](https://doi.org/10.1145/3465481.3470032)

Schrag, C. (1961). A Preliminary Criminal Typology. The Pacific Sociological Review, 4(1), 11–16.[ https://doi.org/10.2307/1388481](https://doi.org/10.2307/1388481)

Taronna, A. (2023). Digital english as a lingua franca : shaping new models through question-and-answer websites. Cambridge Scholars Publishing. Retrieved March 7, 2023, from INSERT-MISSING-URL.

Wasson, J. (2017). Cognitive Defense: Influencing the Target Choices of Less Sophisticated Threat Actors. 13.