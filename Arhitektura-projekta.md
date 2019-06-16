2.Arhitektura projekta

![WhatsApp Image 2019-06-16 at 10 36 54 PM](https://user-images.githubusercontent.com/33286611/59569283-56a2b800-9087-11e9-96f3-5f3fd2853d24.jpeg)

- EfDataAccess imace referencu ka Domenu
- EfCommans imace referencu ka Aplikacionom sloju i EfDataAccess sloju,
- Domenski sloj ne nezavistan i nema referencu ni prema kome 
- Aplikacioni sloj nema referencu ni prema kome
- Aplikacije Web i Api Aplikacija imace reference prema Aplikacionom sloju, EfCommands sloju i EfDataAcces sloju
