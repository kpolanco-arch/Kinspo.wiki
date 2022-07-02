{
  entities: {
    users: {
      1: {
        id: 1,
        email: "demo@gmail.com",
        name: "DEMO USER",
        username: "DEMO_2022"
      },
      
    pins: {
      1: {
        id: 11,
        title: "Glass Pavilion", 
        description: "Glass Pavilion at Toledo Museum, Toledo USA – SANAA"
        image_url: "https://i.pinimg.com/564x/ee/37/20/ee372076574a0599980a10b144d12d72.jpg",
        creator_id: "1",
        board_id: "1",     
      },
      
    saved: {
        1: {
           id: 1, 
           pin_id: 2,
           creator_id: 1,
           board_id: 1,
        },
    boards: {
        1: {
           id: 1, 
           name: "Art Inspo",
           description: "My art board",
           creator_id: 1 ,
           pin_ids: 1
        },
    }
  },
  ui: {
    ...
  },
  errors: {
    ...
  },
  session: { currentUserId: 1}
}