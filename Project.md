# Description
Searching for a pet to adopt should not have to be as difficult as it is now. Currently, researching options for pets to adopt takes a user through many sources that are at once dubious and difficult to use. Even the most centralized database for adoptable animals, Petfinder, is hard to navigate and archaic in design. A solution is to take Petfinder’s database, which is regularly updated and rich with information, and present it to end users in a product that is more tailored to popular browsing habits, and is stripped down with respect to its user interface so that it looks more pleasant and less cluttered.

# Domain Objects
## Pet profile
Includes written description of a pet, as well as at least one photo of them (or a placeholder photo) and information about their age and sex.
Relationships with other domain objects
  - Can belong to a shelter
  - Can belong to another breed of animal
## Animal shelter 
Includes the shelter's address and contact information, as well as a list of pets available for adoption there.
Relationships with other domain objects
  - Can have a list of pet profiles
  - Can have a list of animal breeds it has available
## Animal breeds
Includes a list of the characteristic of the breed such as patience with children, need for attention, and intelligence.
Relationships with other domain objects:
  - Can belong to a pet profile
  - Can belong to a shelter

# Human Users:
## Person wanting to adopt animal: 
### Goals: 
  - Can save animal profiles to a list
  - Can view information about a particular shelter
  - Can filter search for animals to adopt
### Relationships with other users:
  - Can contact shelter owners to inquire about an animal
  - Can post comments to stories of already adopted animals
### Relationships with domain objects:
  - Can save a pet's profile
  - Can view a list of animals a shelter has to offer
## Person running an animal shelter:
### Goals:
  - Can communicate with potential adopters
  - Can post a pet's profile
  - Can post information about the shelter
### Relationships with other users:
  - Can review requests to adopt from other users
  - Can post comments to stories of already adopted animals
### Relationships with domain objects:
  - Can post pet profiles 
  - Can edit shelter information
## Person who has previously adopted:
### Goals:
  - Can view more pets to adopt
  - Can post a story about previous adoption
  - Can contact shelter for questions
### Relationships with other users:
  - Can contact a shelter for questions
  - Can reply to people who commented on their stories
### Relationships with domain objects:
  - Can view more pets to adopt
  - Can find out more information on certain breeds