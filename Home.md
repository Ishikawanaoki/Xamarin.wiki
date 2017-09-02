Welcome to the Xamarin wiki!

[GitHub](https://github.com/)
> AABC
***

_**Span Elements**_
_強調_
__強調__

`
namespace MyFirstApp
{
	[Activity (Label = "MyFirstApp", MainLauncher = true, Icon = "@drawable/icon",
	           ScreenOrientation = Android.Content.PM.ScreenOrientation.Landscape)]
	public class MainActivity : Activity
	{
	}
}
`

★Use UML for Show my idea
[yUML](https://yuml.me/diagram/scruffy/class/samples)


![](http://yuml.me/diagram/scruffy/class/[Customer]<>1->*[Order] "yUML")

<img src="https://yuml.me/diagram/scruffy/class/[note: How to Run App!{bg:cornsilk}],[XamarinApp]<->[AndroidSDK], [XamarinApp]<->[iOSSDK], [AndroidSDK]<->[.NETLib],[XamarinApp]<->[.NETLib], [.NETLib]<->[MonoRT], [MonoRT]*-*>[Studio], [iOSSDK]<->[.NETLib], [.NETLib]<->[MonoRT], [.NETLib]<->[XamarinBH], [XamarinBH]<->[XamarinStudio], [MonoRT]<->[XamarinStudio]" > 
<img src="https://yuml.me/diagram/scruffy/class/[note: You can stick notes on diagrams too!{bg:cornsilk}],[Customer]<>1-orders 0..*>[Order], [Order]++*-*>[LineItem], [Order]-1>[DeliveryMethod], [Order]*-*>[Product], [Category]<->[Product], [DeliveryMethod]^[National], [DeliveryMethod]^[International]" > 
<img src="https://yuml.me/diagram/scruffy/activity/(start)-><a>[kettle empty]->(Fill Kettle)->|b|,<a>[kettle full]->|b|->(Boil Kettle)->|c|,|b|->(Add Tea Bag)->(Add Milk)->|c|->(Pour Water)->(end),(Pour Water)->(end)" > 

<img src="https://yuml.me/diagram/scruffy/usecase/(note: figure 1.2{bg:beige}), [User]-(Login),[Site Maintainer]-(Add User),(Add User)<(Add Company),[Site Maintainer]-(Upload Docs),(Upload Docs)<(Manage Folders),[User]-(Upload Docs), [User]-(Full Text Search Docs), (Full Text Search Docs)>(Preview Doc),(Full Text Search Docs)>(Download Docs), [User]-(Browse Docs), (Browse Docs)>(Preview Doc), (Download Docs), [Site Maintainer]-(Post New Event To The Web Site), [User]-(View Events)" > 


