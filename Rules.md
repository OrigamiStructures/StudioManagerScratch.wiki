## User rules
- Each user is identified by a valid email address
- Each user owns one collection of artworks
- Users can manage other users, and control their artworks
  - Permission to do so must be two part, with emails sent to "potential client" users for approval
- Site administrators will need to have access to all management functions
  - This should also require some kind of time-limited permission given by the controlled user

## Artwork rules
- Every artwork has at least one
  - Edition
  - Format
  - Piece
- Every artwork is owned by a single user
- An artwork can be created as a singleton, meant to be a single piece of art
  - In the case of a singleton, the Edition, Format, and Piece records are created, but are managed as if they don't exist. The user interacts with the Artwork directly as a Piece, with full disposition control. *There may be special disposition rules that effect singletons*

## Edition rules
This is an edit. How is it managed by github?
Do we get notified?
## Format rules
## Piece rules
## Disposition rules
## Images
![Test](http://g.origamistructures.com/w_img/UserInterface.png)