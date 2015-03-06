A bit of background:

There are several layers of testing within Alfresco. It used to be that all testing was done manually - this grew to take months at the end of a development cycle, so we started automating tests. We've got an offshore test team who are going through the backlog of manual tests and are automating them (there is still a bunch of manual tests run for each release). As is often the case, the quality of that off-shored work varies and some of the tests are more fragile than others. All the tests are open source, so you should be able to run them. Michael Suzuki, an engineer based in Maidenhead heads up that team, he did a talk at Summit on it:
Code: Share-PO project (PO stands for Page Object, and abstracts Share pages into objects): https://github.com/Alfresco/community-edition/tree/master/projects/share-po
Summit session: https://summit.alfresco.com/london/sessions/testing-strategies-your-alfresco-add-ons

The other layer of testing is for the Aikau project. That uses Intern for unit style testing of isolated components, with mocked XHR requests. That's run through grunt tasks either locally or against a vagrant VM. Again the tests and tasks are all available to you.
Code: https://github.com/Alfresco/Aikau/tree/master/aikau/src/test/resources
Build/Run: 
   - Vagrant: https://github.com/Alfresco/Aikau/tree/master/aikau/src/test/vagrant
   - Grunt: https://github.com/Alfresco/Aikau/tree/master/aikau/src/grunt

Having recently joined the Records Management team, I was asked to take a look at the UI testing and suggest how we can streamline it. (We've got a little bit more freedom in the RM team; it's developed purely as an extension to Alfresco so we don't necessarily have to follow the processes other teams use) My recommendations were for three levels of testing:
1) Share-PO style tests for end-to-end testing of specific user stories (requires full stack with live data)
2) Functional testing of non-Aikau Share extensions using Intern with a mocked repo (mock repo using wiremock so we only require a running Share instance)
3) Aikau extensions should be unit tested with Intern using the same approach as Aikau team (standalone surf testApp).
My full notes are here: https://www.evernote.com/l/AAThJIIgpSJOaaU_wF9YYD766SVQM15BbCA

Anything that we do on the RM team will be open source (Roy is very committed to making sure we don't go down the route of adding Enterprise only features), so you'll be able to benefit from anything we set up (e.g. a mocked repo). Watch the Github mirror for details (although I'm hoping will move the whole project to GitHub at some point).

I'm not sure that I'd write or expect addon maintainers to write Share-PO tests if I were you, personally I think they're too heavy weight for the job, introduce too much abstraction, don't run reliably and are a pain to debug. Having said that, they are available to you, have pretty good coverage of some of the out of the box features of Share (and the coverage is increasing) so if you run our tests it might be a good smoke test to highlight any issues after an addon has been installed or prior to a release of the Distro.

For new tests you write, I think Intern is a good choice (although I can't remember why we chose it over other JS test runners, tbh). Whether you run those tests against a full repo, Share with a mocked back end, or a cut down test app is up to you (I think we need all three internally, you may not, though).

The best docs for Intern tests are the Leadfoot API: https://theintern.github.io/leadfoot/
There have been blogs explaining Aikau's use of it: https://blogs.alfresco.com/wp/developer/?s=intern+aikau+test
and of course, our recent TTL might be of use if you've not already seen it: 
Video: https://www.youtube.com/watch?v=LvF84-t8O5I
Slides: http://www.slideshare.net/davidwebstercognite/aikau-testing-tech-talk-live-83-20150204

Thank you to David Webster for providing this information

