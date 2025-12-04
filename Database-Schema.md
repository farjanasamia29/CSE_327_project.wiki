4.1 Collections
User
{
  _id,
  name,
  email,
  passwordHash,
  preferences: { interests: [], budgetRange },
  savedTrips: []
}

Itinerary
{
  _id,
  userId,
  tripName,
  startDate,
  endDate,
  activities: []
}

Budget
{
  itineraryId,
  plannedCost,
  actualCost
}

