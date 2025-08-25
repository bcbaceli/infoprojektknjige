<template>
  <v-container>
    <v-row>
      <v-col>
        <v-dialog
      v-model="addDialog"
      width="500"
    >
      <template v-slot:activator="{ on, attrs }">
        <v-btn
          color="red lighten-2"
          dark
          v-bind="attrs"
          v-on="on"
        >
          Dodaj knjigu          
        </v-btn>
      </template>

      <v-card>
        <v-card-title class="text-h5 grey lighten-2">
          Dodaj knjigu
        </v-card-title>

        <v-card-text>
          <NewForm/>
        </v-card-text>

        <v-divider></v-divider>

        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn
            color="primary"
            text
            @click="addDialog = false"
          >
            Dodaj
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
      </v-col>
    </v-row>
    <v-row>
      <v-col cols="12">
        <v-text-field
            v-model="search"
            append-icon="mdi-magnify"
            label="Search"
            single-line
            hide-details
        ></v-text-field>
      </v-col>
    </v-row>
        <v-row>
          <v-col
            v-for="book in paginatedBooks"
            :key="book.title"
            cols="12"
            md="3"
          >
          <BookComponent :book="book"/>  
          </v-col>
        </v-row>
        <v-row>
          <v-col cols="12">
            <v-pagination
              v-model="page"
              total-visible="10"
              :length="Math.ceil(totalBooks/perPage)"
              ></v-pagination>
          </v-col>
        </v-row>        
      </v-container>
</template>

<script>
  
  import BookComponent from '../components/BookComponent' 
  import NewForm from '../components/NewForm.vue'
  export default {
    name: 'HomeView',
    components:{
      BookComponent,
      NewForm
    },
    data(){
      return{
        test:'bozena',
        books:[],
        page:1,
        totalBooks:0,
        perPage:20,search:'', addDialog:false

      }
    },
    created(){
      console.log('created');
      this.getData();
    },
    methods:{
      getData(){
        let api="https://api.nytimes.com/svc/books/v3/lists/overview.json"
        this.axios.get(api,{
          params:{            
            'api-key':'A6Hxuy9OjAwUu9aPV4ZXuU7RDaurrZs4'
          }
        }).then((response)=>{
          console.log(response.data);
          this.books=response.data.results.lists.flatMap(list=>list.books);
          this.totalBooks=response.data.num_results;
        });
      }
    },
    computed:{
      paginatedBooks(){
        const start=(this.page - 1)*this.perPage;
        const end=start+this.perPage;
        return this.books.slice(start,end);
      },
      filteredBooks(){
        if (!this.search) return this.books;
        return this.books.filter(book =>
            book.title.toLowerCase().includes(this.search.toLowerCase())
        );
      },
    }


  }
</script>
