# Example code for squirrel script
```squirrel
// Table to hold our Discord CSessions
sessions <- {};

// Wrapper class to manage our session
class CDiscord	
{
	session 		= null;
	connID			= null;
		
	channels 		= null; 	
		
	function constructor()	
	{	
		session 		= ::SqDiscord.CSession();	
		connID			= session.ConnID;	
			
		channels		= { "general" : "channed ID" };	
			
		::sessions.rawset(connID, this);

		// If you turn it ON, make sure you log errors in onError event as no errors will be logged by default until this is enabled
		// If you keep it disabled, the errors will be logged as usual as it used to before
		session.ErrorEventEnabled = true;	
	}	
		
	function Connect(token)	
	{	
		session.Connect(token);	
	}	
		
	function sendMessage(channelID, message)	
	{	
		session.Message(channelID, message);	
	}	
		
	function sendEmbed(channelID, content, embed)	
	{	
		session.MessageEmbed(channelID, content, embed);	
	}	
		
	function onReady()	
	{	
		local embed = ::SqDiscord.Embed.Embed();	
		embed.SetTitle("Title");	
		embed.SetDescription("Description");	
			
		sendEmbed(channels["general"], "content here", embed);	
	}	
		
	function onMessage(channelID, author, authorNick, authorID, roles, message)	
	{	
		print("A message is received by Discord connection at ID: " + connID);	
	}

	function onError(code, message)
	{
		// Log the error
		// Can also be used to skip some errors like Error 429 and Error 5005
		// that spams the console which are not really important to log
		// But make sure you log all other errors as it can be used to debug incase anything bugs out
		print(code.tostring() + " - " + message);
	}
	
	function onDisconnect()
	{
		print("Discord session has disconnected.");
	}
	
	function onQuit()
	{
		print("Discord session has quit.");
	}
}
function onDiscord_Ready(session)	
{	
	if(sessions.rawin(session.ConnID))	
	{	
		local session_s = sessions.rawget(session.ConnID);	
		session_s.onReady();	
	}	
}	
function onDiscord_Message(session, channelID, author, authorNick, authorID, roles, message)	
{	
	if(sessions.rawin(session.ConnID))	
	{	
		local session_s = sessions.rawget(session.ConnID);	
		session_s.onMessage(channelID, author, authorNick, authorID, roles, message);	
	}	
}

function onDiscord_Error(session, errorCode, errorMessage)
{
	if(sessions.rawin(session.ConnID))	
	{	
		local session_s = sessions.rawget(session.ConnID);	
		session_s.onError(errorCode, errorMessage);	
	}
}

function onDiscord_Disconnect(session)
{
	if(sessions.rawin(session.ConnID))	
	{	
		local session_s = sessions.rawget(session.ConnID);	
		session_s.onDisconnect();	
	}
}

function onDiscord_Quit(session)
{
	if(sessions.rawin(session.ConnID))	
	{	
		local session_s = sessions.rawget(session.ConnID);	
		session_s.onQuit();	
	}
}

myDiscord <- CDiscord();	
myDiscord.Connect("token");	
//Important: Please use `::` (Global scope operator) to access global variables inside `CDiscord` class.