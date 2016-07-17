````
state("DOOMx64")
{
	// Timer restart when you exit a loading screen 
	// (You have to press space)
	// So basically here you can chill during loading
	//bool isLoading: 0x31D3B10;


	// Timer restart when "real" loading is finished 
	// (even if you don't press space, the time WILL start)
	// Here you need to spam the spacebar during loading screen
	bool isLoading: 0xB99B1E4;
	


	bool isIntro: 0x02959360, 0x18, 0x130, 0x18f0;

	string20 mapName: 0x01D52D40, 0x74, 0x280, 0xC0, 0x15C;
	// Offset order must be reversed
	

	float bossHealth: 0x03084EF8, 0x30, 0x4E8, 0x2D8, 0x1B4;
	bool finalHit: 0x308CB7C;
}
//    0x14B99B1E4   <= Theorical addr for isloading, don't need 140000000 as it is DOOMx64 Addr
//    0x043402DF  <= Theorical ddr for map
//

//state("DOOMx64vk")
//{
//	bool isLoading : 0x308C930;
//	bool canStart : 0x2839D44;
//	bool start : 0x337CA9C;
//	bool mainMenu : 0xAD03804;
//	string20 mapName : 0x318AFE8;
//	float bossHealth : 0x03084EF8, 0x30, 0x4E8, 0x2D8, 0x1B4;
//	bool finalHit : 0x308CB7C;
//}

startup
{
// runs when the script is loaded
print("START");
print("START");
print("START");
print("START");
print("START");
print("START");
print("START");
print("START");


}

init
{
// run when game process is found for the first time or again (e.g after restart)

vars.test2 = "a";
vars.fps = 0;
refreshRate = 5;

print("INIT");
print("INIT");
print("INIT");
print("INIT");
print("INIT");
print("INIT");

//5368709120
//test for loading map
Byte[] mem = memory.ReadBytes(modules.First().BaseAddress + 33560750 + 114, 500);
//Byte[] mem = memory.ReadBytes(modules.First().BaseAddress, modules.First().ModuleMemorySize);

// Print hexa like AA-E5-F6
//print("array: " + BitConverter.ToString(mem));

//b[i].ToString("X2") + " "
int		i = 0;
String	memcont = "";
String	hexa = "";
String	output = "";
bool	notnull = false;
int		linenum = 0;


foreach (Byte oct in mem)
	{
		i += 1;		
		//oct.
		//hexa = hexa + BitConverter.ToString(oct) + "-";
		hexa = hexa + oct.ToString("X2") + " ";
		//str//print(oct.ToString("X2")); // Convert Single Byte to hex string of 2 chars
		if (Convert.ToChar(oct) >= 65 && Convert.ToChar(oct) <= 122) 
		{
			memcont = memcont + Convert.ToChar(oct).ToString();
			notnull = true;
		}
		else
		{
			memcont = memcont + ".";
		}
	
	
		if (i == 250)
		{
			//print(": " + hexa + "\t" + memcont);

			//if (notnull == true)
			//	print(linenum.ToString("D5") + ": " + "\t" + memcont);
			//	print(linenum.ToString("D5") + ": " + hexa + "\t" + memcont);
			
			// Case insensitive
			if (memcont.IndexOf("loading", StringComparison.OrdinalIgnoreCase) >= 0)
				print(linenum.ToString("D5") + ": " + "\t" + memcont);


			//if (memcont.Contains("loading"))
			//	print(linenum.ToString("D5") + ": " + "\t" + memcont);


			notnull = false;
			i = 0;
			hexa = "";
			memcont = "";
			linenum += 1;
		}

		//isLoadingMap 134243 * 250   (dans les 250 bytes de ça il y a)


		//Convert.ToChar(oct)
		//print(Convert.ToInt32(oct).ToString());
	}

}

shutdown
{
print("STOP");
print("STOP");
print("STOP");
print("STOP");
print("STOP");
print("STOP");
}

update
{
	// Address pointer en hexa
vars.fps += 1;
print("UPDATE" + vars.fps.ToString());

//vars.test2 = memory.ReadString(modules.First().BaseAddress, 10);
//print(vars.test2);


long baseaddrVal = modules.First().BaseAddress.ToInt64();
String baseaddrstr = modules.First().BaseAddress.ToString();

//.ToString("X");
// Hex value
//print("baseaddval hex: " + baseaddrVal.ToString("X"));
// Dec value
//print("baseaddval dec: " + baseaddrstr);

//print(modules.First().ModuleMemorySize.ToString());

//Byte[] mem = memory.ReadBytes((IntPtr)0x140000000, 10);

print("loading: " + Convert.ToInt32(current.isLoading).ToString());

//print(Convert.ToChar(memory.ReadValue<byte>(modules.First().BaseAddress)).ToString());
//print(Convert.ToChar(memory.ReadValue<byte>(modules.First().BaseAddress + 0x01)).ToString());
//print(Convert.ToChar(memory.ReadValue<byte>(modules.First().BaseAddress + 0x02)).ToString());
//print(Convert.ToChar(memory.ReadValue<byte>(modules.First().BaseAddress + 1)).ToString() + "" + "test");



//0x043402DF
//0x03084EF8 + 0x30 + 0x4E8 + 0x2D8 + 0x1B4
//Byte[] mem = memory.ReadBytes((IntPtr)(0x043402DF), 500);
Byte[] mem = memory.ReadBytes(modules.First().BaseAddress, 500);

int		i = 0;
String	memcont = "";
String	hexa = "";
String	output = "";
bool	notnull = false;
int		linenum = 0;


foreach (Byte oct in mem)
	{
		i += 1;		
		hexa = hexa + oct.ToString("X2") + " ";
		if (Convert.ToChar(oct) >= 65 && Convert.ToChar(oct) <= 122) 
		{
			memcont = memcont + Convert.ToChar(oct).ToString();
			notnull = true;
		}
		else if (Convert.ToChar(oct) == 1)
		{
			memcont = memcont + "1";
		}
		else
		{
			memcont = memcont + ".";
		}
	
		if (i == 250)
		{
			//if (notnull == true)
				print(linenum.ToString("D5") + ": "  + "\t" + memcont);
			
			notnull = false;
			i = 0;
			hexa = "";
			memcont = "";
			linenum += 1;
		}	
	}




//print(memory.ReadString(&current.mapName, 256));
//print(old.mapName.ToString());
print(current.mapName);

}
start
{
	// start the timer
	return false;
	//return (current.mapName.StartsWith("intro") && (!old.start && current.start) && !current.isLoading && current.canStart);
}

isLoading
{
	// Stop timer as long as return = true
	return current.isLoading;
}

split
{
	print ("SPLIT");
	print ("splitfps" + vars.fps.ToString());
	//Credit goes to sychotixx for this most of this code as well as the map name pointer // Create a split
	
																										// We were not in the mainmenu => !old.mainMenu
	//return (current.mapName != old.mapName);
	return (current.mapName != null && current.mapName != "" && old.mapName != current.mapName && !old.mapName.Contains("menu"));

//	return (current.mapName != null && current.mapName != "" && old.mapName != current.mapName && !old.mainMenu) || (!current.finalHit && current.bossHealth == 1);
}

exit 
{ 
	// stop timer when game exit (like when the game crashes)
	timer.IsGameTimePaused = true; 
}

reset
{
	print("RESET");
	return (false);
	//return current.mapName.StartsWith("intro") && !current.canStart && !current.mainMenu && current.start && !current.isLoading;
}
````