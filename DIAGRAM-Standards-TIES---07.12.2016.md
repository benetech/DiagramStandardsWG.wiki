Notes for Production processes & Systems + DIAGRAM standards Group con Call

Date: July 12, 2016 at 15:00 UTC

#Participants:
George Kerscher
Avneesh Singh
Charles Lapierre
Jason White
Lloyd Rasmussen
Romain Deltour

#Important discussions & action items
##1.Discussions for Braille code metadata, for including country/region
information in Braille code.

Lloyd: Jason did most of the writing, I contributed some examples.

Jason: Basically we have framework, and we need to decide how it is and what changes are required. If we decide to proceed in this way then we need to have a volunteer for developing registry.

Charles: Will this proposal go in AccessibilityFeature?

Avneesh: We already have AccessibilityFeature=Braille, and schema.org allows us to use'/' for representing hierarchy. So, we are actually developing best practices for representing Braille codes within schema.org bounds.

Lloyd: it means that it provides information about multiple things in the document. it informs that this kind of Braille is present in publication, but does not tells where it is.

Jason: Where we say that 1 or more identifiers for Braille codes, we should say more than 0 identifiers.

Charles: Is this discussion on email, or also pulled in wiki document that which was pointed by Avneesh?

Jason & Lloyd: It is not updated on wiki yet.

Avneesh: It would be better to have everything on this wiki page.

Jason: I can write the page with mark-down.

Charles: I can send you the mark-down of existing page.

George: Do we need to do something with the Perkins document that Lloyd sent.

Lloyd: I will have to talk to Judie for concerns and permissions for using it.

George: Is it maintained by someone in Perkins?

Lloyd: I doubt that anyone is maintaining it, it comes out once in many years. So, it may be a project for them, whenever they want to do. 

Jason: can we have survey among DAISY members for list of Braille codes that they use or they know.

George: Braille people are pretty active in DAISY Consortium. NORDIC group have their Braille project, we have ABC and also Dipendra on developing country side. APH in US can also provide information. Are we thinking of crating the registry ourselves?

Jason: Yes it looks so. it can be stored on a webpage somewhere, may be on DAISY webpage.

Lloyd: the IFLA libraries for the blind section can be an organization working on it.

Charles: We can have a link on W3C accessibilityFeature wiki, pointing to the registry, which may be hosted by DAISY.

Avneesh: I think IFLA libraries for blind section can be quite helpful as if they participate actively.

George: We are trusting Steve Noble to represent us, May be we can get in touch with him and have the Braille registry included in his presentation.

Avneesh: Lets continue work on what is our hands, i.e. the best practices for representing Braille codes. And we should carry on collaborations for registry in parallel.

Jason: Should I recreate the page on DAISY Github wiki?

Charles: The title of existing page says something different.

Avneesh: We can archive the existing page, and create a new one with the updated proposal.

Jason: Ok, I will write a new page before the next call.

##2.Update for action item: George & Avneesh to Get in touch with some key
members for establishing a dialog with DAISY players developers, for
encouraging them for coming up with EPUB 3 reading systems.

George: we talked to Arne-NLB, Maarten-Dedicon, And Andrew-vision Australia. We are in agreement that we want to make sure that reading systems should support EPUB 3.

There are lot more accessibility features in EPUB 3, but members cannot distribute in it. NLB is actually downgrading to DAISY after getting files in EPUB 3 from their service providers.  Another issue is regarding devices, many old CD players are still in use, and it would be difficult to migrate them to EPUB3. On the other hand, some of our friends are more aggressive, Pyxima already has EPUB 3 app which was tested by us on epubtest.org, and Dolphin is working on new platform which will also support EPUB 3.

Avneesh: Pyxima app scored near to 80%. More than accessibility it has usability. It is based on DAISY app, so it is simpler to use as compared to other EPUB 3 apps.

George: I could not get Plextor to test yet. I should also contact Bookport (APH), we can test that app also.

Avneesh: All of us agreed to have a joint call with aggressive members and reading system developers in late August. We have NLB, Dedicon, Vision Australia, Lloyd from NLS also wants to participate in it. Charles, I think Benetech also wants to be a part of the group?

Charles: Yes, we should.

##3.We decided to accomplish the common goals of TIES project and DIAGRAM
standards group collectively. What should we have in this year's priorities?
The goals are listed at:
https://github.com/benetech/DiagramStandardsWG/wiki/Charter

George: looking at those items. the first one is working with Jenena and clarifying details element and mechanism for linking extended descriptions. And make sure that HTML 5.1 is in alignment with what we need. Once we have this clarification then we should update DIAGRAM's recommendations for images.

In the goal about transforming content model to HTML. Are we thinking about xslt, or are we talking about something bigger.

Avneesh: It is about something bigger. Everything in publishing space is leaving xml and moving to HTmL 5, so this is for creating alignment with it.
George: Diagrammar has semantic in it. if we move that over to html 5, then we also need to add semantics through ARIA roles or EPUB:type.

Charles: Yes, it is important to align Diagrammar with EPUB.

Avneesh: EPUB:type may be less of a problem as it is IDPF, whereas on W3C side, we do not know what is plan after ARIA 1.1.

Jason: If you have web components then you carry semantics in the element, and you should make sure that you should have that possibility.

Charles: We just got one of image sample book added by using web components with Diagrammar. We have it working inside EPUB, and have tested in readium. It is good. We will share it when we are happy with it.

George: It would involve work to move semantics to other representation. Even if EPUB:type is easier, the personalization will happen through ARIA.

Jason: it is under ARIA but it is not supposed to be built on ARIA technology. There is an understanding that it is not necessary to have personalization  based on ARIA.

George: is there research component here?

Jason: APA group cannot come up with candidate recommendation, but the task force can take up research questions for accessibility in W3C. So the task force can take up personalization questions.
We have very good work on web components we can use it
other is DPUB roles in ARIA. it is on different track. I do not know what would be extension work after that. ARIA is saying that they will work on ARIA 2.0 after ARIA 1.1 is released.

Charles: Diagrammar roles will not get into ARIA 1.1, Work of ARIA 1.1 will finish soon.

Jason: DPUB is on different document, may be it can be revised with diagrammar roles.

George: Collision of names and descriptions can be problem here. Also, we may not be only one in the publishing space where it is used.

Jason: Basically we are looking in xml syntax, webcomponents syntax, Html 5 and ARIA syntax. We should prioritize what we want to do.

Charles: may be we should bring it up to diagram community at higher level. We can provide these recommendations, and then decide where to go. We got push back from Readium, for implementing webcomponents in reading systems. So, many things are there to think.

George: The first 2 priorities for us are clarification of details elements and updating approaches on DIAGRAM center accordingly, and to work on MathML, as we discussed on EPUB 3.1 call. I will also send this MathML approach to W3C MathML working group.

##4.Next call.
Date: August 2, 2016
Time: 15:00 UTC

##Action Items
*	Jason: write a new wiki page for DAISY Github, for the refined proposal for Braille codes approach.
*	Lloyd: Check with Judie, for the permissions of using Braille codes from Perkins Braille document.
*	George: Contact Steve Nobles for including registry for Braille codes in his presentation for IFLA libraries for blind section
*	George: Get in touch with Bookport for testing their support for EPUB. 
*	George & Charles: Get clarification for Html details element and mechanism for linking the extended descriptions from Jenena (ARIA group).
*	George & Charles: Get in touch with DIAGRAM community to decide on approach for changing representation of current Diagrammar to Html / webcomponents etc.
