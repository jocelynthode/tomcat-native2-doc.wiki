# Logbook

## Week 1 (29.02-06.03)
Nothing, project is chosen

## Week 2 (07.03-13.03)
### First meeting

Setup of the different git repositories, download of the code, read the doc and start playing with Undertow, ssl-experiments and tomcat-native.

### Later in the week

Learn more about Tomcat, JBoss and Java EE in general.

Build Undertow alone and play with the given examples. Work with Redhat by email to help build Undertow with ssl-experiments. 

Ask them more explanation about the current state of SSL in tomcat and Undertow and what has to be done in our project.

## Week 3 (14.03-20.03)

Undertow with OpenSSL is now building successfully. 

Take a deeper look into tomcat-native and guess how much work is needed to keep OpenSSL without the APR. 
Start working on the presentation's slides due for March 18th

19.03 : Rework the presentation slides based on the feedback received by email and continue looking at tomcat-native source code. 

Wrote a project goals page to clarify the project goals

## Week 4 (21.03-28.03)

21.03 : Final rework of the slides

23.03 : Initial presentation to Rémy Maucherat on Hangout.

24.03 : Initial Presentation in Neuchâtel

The rest of the week was dedicated to work on the Initial plan using feedback received during the presentation in Neuchâtel.

## Week 5 (29.03-05.04)

We can now run Tomcat with Tomcat-native using OpenSSL. We're finding which files we should modify and/or remove.

We removed a lot of classes and function useless when not using the APR connector in both Tomcat and Tomcat Native


## Week 6 (06.04-12.04)
06.04:
We ran Tomcat tests that are linked to OpenSSL and our modified Tomcat and Tomcat Native still passed them.
We now start removing APR and picking some code from APR and/or rewriting some parts so that we can drop APR altogether.

09-10.04: We removed a lot of APR and used a lot from ssl-experiments. We still have to include alpn.c, clientcert.c and options.c into tomcat-native.

We are a bit late from the workplan.

11.04: We went on removing code from APR and refactoring code of ssl-experiments. At the end of the day, the code was compiling and running again, with very little left of APR.

## Week 7 (13.04-20.04)
13.04: At first it wasn't clear if it would be better to link OpenSSL to tc-native at compilation (the current way in tc-native) or at runtime. After some discussion, RedHat told us they would prefer to link at runtime especially since most of the work needed to support this was already done in ssl-experiments.

We started refactoring our code in a `dynload` branch.

14.04: We went working at RedHat to speed up the completion of the first task. We could successfully compile and run the code without using the APR at all. However the code still requires some clean-up.

In the afternoon we continued working on dynamic loading. The code now compiles but doesn't run.

18.04 : We stopped working on Dynamic Linking. Reasons are explained in the dedicated wiki page. We started to write down every Class that were needed for Tomcat Native in both Undertow and Tomcat. We also found a bug with setCertificate

19.04: We fixed the setCertificate bug. We merged most of the classes that needed work for Tomcat native to work in Undertow. For the rest we are not sure what to keep and have asked by email. We have to see if we're not missing Any class that we should use in Undertow from Tomcat or vice versa

## Week 8 (21.04-28.04)
We looked at Undertow's code to see the differences between Undertow and Tomcat and listed these in the wiki. We also cleaned the last bit of NPN.

At the end of the week we figured out what dependencies we need for Tomcat Native to work in Undertow. We added these and we started an example in Undertow to start a webserver with HTTPS using TCN2. This is not working yet.

## Week 9 (29.04-06.05)

Remy tried our APR-less prototype and it worked for him, with no performance loss compared to the original tc-native.

We started working on the midpoint presentation. We re-used the diagram made for the initial plan, with some adaptations to make it readable in a slide. We sent the presentation draft to Redhat and modified it according to their feedback.
Besides, we also agreed on keeping a different SSLContext initialization mechanism in tomcat-native and undertow, at least for now.

On Wednesday we went working at Redhat to do a rehearsal of our presentation in front of Jfclere, with Remy and Stuart in visio-conference. Later in the day, we succeeded in using tcn2 with Undertow, although it is still very hackish and only works with HTTP/1.1.

## Week 10 (07.05-14.05)
07.05 : We refined the slides based on last week's feedback. We still have to refine the figures.

09.05 : We made our TCN2 + Undertow example work with HTTP/1.1 and H2. The prototype is still "hackish".

## Week 11 (15.05-22.05)
16.05: We moved all the classes from Tomcat that were not needed in it to Tomcat Native 2, as well as importing the classes needed in Undertow. We tested our new library and everything seems to work.

## Week 12 (23.05-30.05)
23.05 : We fixed the ability to use Alpn or not in TCN2. We also started to merge OpenSSL 1.1 in TCN2.

28.05 : We finished merging OpenSSL 1.1 in TCN2

## Week 13 (31.05 - 06.06)

01.06 : We started writing the presentation and put in place the skeleton of the final report.

## Week 14 (07.06 - 14.06)

Nothing was done this week due to the exams.

## Week 15 (15.06 - 22.06)
17.06 : We tested TCN2 to verify some possible memory leaks. For that we used h2load.