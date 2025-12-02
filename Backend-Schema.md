<html><body>
<!--StartFragment--><html><head></head><body><h1>Skill Swap Database Schema</h1>
<h2>Overview</h2>
<p>This document outlines the database structure for the skill-swapping platform where users can exchange skills peer-to-peer.</p>
<hr>
<h2>Tables</h2>
<h3>👤 users (Existing)</h3>
<p>Core user profiles with authentication and profile information.</p>

Field | Type | Key | Description
-- | -- | -- | --
id | string | PK | Unique user identifier
email | string |   | User email address
displayName | string |   | Public display name
firstName | string |   | User's first name
lastName | string |   | User's last name
createdAt | timestamp |   | Account creation date
profileImage | string |   | URL to profile picture
bio | string |   | User biography/description
location | string |   | User's location


<p><strong>Relationships:</strong></p>
<ul>
<li>Belongs to one <code>swap</code></li>
<li>Written by one <code>user</code> (reviewer)</li>
<li>About one <code>user</code> (reviewed)</li>
</ul>
<hr>
<h2>Key Relationships Summary</h2>
<pre><code>users (1) ──→ (N) userSkills ←── (N) skills (1)
users (1) ──→ (N) offers
offers (1) ──→ (1) swaps ←── (N) users (2)
swaps (1) ──→ (N) messages ←── (N) users
swaps (1) ──→ (N) reviews ←── (N) users
</code></pre>
<hr>
<h2>How It All Works</h2>
<h3>1. <strong>Skills Discovery</strong></h3>
<ul>
<li>Users browse the <code>skills</code> catalog by category</li>
<li>Users add skills to their <code>userSkills</code> (marking as offering or seeking)</li>
</ul>
<h3>2. <strong>Creating Offers</strong></h3>
<ul>
<li>Users create <code>offers</code> specifying:
<ul>
<li>What skill they're offering to teach</li>
<li>What skill they want to learn</li>
</ul>
</li>
<li>Offers remain active until matched</li>
</ul>
<h3>3. <strong>Matching &amp; Swaps</strong></h3>
<ul>
<li>When two users' offers align, a <code>swap</code> is created</li>
<li>Status moves through: pending → accepted → scheduled → completed</li>
</ul>
<h3>4. <strong>Communication</strong></h3>
<ul>
<li>Users communicate via <code>messages</code> within their swap</li>
<li>Messages are scoped to keep conversations organized</li>
</ul>
<h3>5. <strong>Reviews &amp; Reputation</strong></h3>
<ul>
<li>After completion, both users leave <code>reviews</code></li>
<li>Reviews build reputation and trust</li>
</ul>
<hr>
<h2>Implementation Notes</h2>
<h3>Database Type</h3>
<ul>
<li>Designed for Firebase/Firestore (document-based)</li>
<li>Can easily adapt to SQL (PostgreSQL, MySQL)</li>
<li>String IDs work well with Firebase auto-generated IDs</li>
</ul>
<h3>Indexes to Consider</h3>
<ul>
<li><code>userSkills</code>: Index on <code>userId</code>, <code>skillId</code>, <code>isOffering</code>, <code>isSeeking</code></li>
<li><code>offers</code>: Index on <code>userId</code>, <code>status</code>, <code>offeringSkillId</code>, <code>seekingSkillId</code></li>
<li><code>swaps</code>: Index on <code>user1Id</code>, <code>user2Id</code>, <code>status</code></li>
<li><code>messages</code>: Index on <code>swapId</code>, <code>senderId</code>, <code>receiverId</code>, <code>read</code></li>
<li><code>reviews</code>: Index on <code>reviewedUserId</code></li>
</ul>
<h3>Status Enums</h3>
<p><strong>Offer Status:</strong></p>
<ul>
<li><code>active</code> - Available for matching</li>
<li><code>matched</code> - Converted to a swap</li>
<li><code>cancelled</code> - User cancelled</li>
<li><code>expired</code> - Time limit reached</li>
</ul>
<p><strong>Swap Status:</strong></p>
<ul>
<li><code>pending</code> - Waiting for acceptance</li>
<li><code>accepted</code> - Both users agreed</li>
<li><code>scheduled</code> - Time/date set</li>
<li><code>completed</code> - Successfully finished</li>
<li><code>cancelled</code> - Either user cancelled</li>
</ul>
<hr>
<h2>Future Enhancements</h2>
<h3>Phase 2 Tables</h3>
<ul>
<li><code>notifications</code> - Real-time alerts for matches, messages, reviews</li>
<li><code>favorites</code> - Users bookmark interesting offers</li>
<li><code>skillCategories</code> - Hierarchical skill organization</li>
<li><code>availability</code> - Scheduling preferences and calendar integration</li>
</ul>
<h3>Phase 3 Features</h3>
<ul>
<li>User verification badges</li>
<li>Skill endorsements from completed swaps</li>
<li>Group swaps (workshops with multiple participants)</li>
<li>Premium/featured listings</li>
<li>Payment integration for premium skills</li>
</ul>
<hr>
<h2>Questions or Suggestions?</h2>
<p>Feel free to open an issue or reach out if you have questions about the schema design!</p></body></html><!--EndFragment-->
</body>
</html>