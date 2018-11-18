package com.example.util.bemavisado;

import android.content.ContentValues;
import android.content.Context;
import android.database.Cursor;
import android.database.sqlite.SQLiteDatabase;
import android.database.sqlite.SQLiteOpenHelper;


public class BancodeDados extends SQLiteOpenHelper {

    //Todas ad tabelas:
    private static final String Banco = "banco.db";
    private static String TABELA_USUARIO = "tb_usuario";
    private static String COLUNA_COD = "codigo";
    private static String COLUNA_NOME = "codigo";
    private static String COLUNA_DNASC = "data_nasc";
    private static String COLUNA_TEL = "telefone";
    private static String COLUNA_EMAIL = "email";
    private static String COLUNA_CHAVE = "chave";
    private static String COLUNA_SENHA = "senha";

    private static String TABELA_INCIDENTE = "tb_incidente";
    private static String COLUNA_CODINC = "codigo_inc";
    private static String COLUNA_TIPOINC = "tipo_inc";
    private static String COLUNA_DATAINC= "data_inc";
    private static String COLUNA_PONTOREF = "ponto_ref";
    private static String COLUNA_LONGITUDE = "longitude";

    private static String TABELA_TIPOINC = "tb_tipoinc";
    private static String COLUNA_CODI = "codigo";
    private static String COLUNA_NOMEINC = "nome-inc";

    private static String TABELA_HISTORICO = "tb_historico";
    private static String COLUNA_CODHIS = "codigo";
    private static String COLUNA_NOMEHIS = "nome_hist";
    private static final int VERSAO = 1;

   public BancodeDados(Context c) {
       super(c, Banco, null, VERSAO);}



    @Override
    public void onCreate(SQLiteDatabase db){

//Criação das tabelas

            String QUERY_COLUNA = " CREATE_TABLE " + TABELA_USUARIO + "("
                    + COLUNA_COD + " INTERGER PRIMARY KEY autoincrement, " + COLUNA_NOME +  " TEXT, " + COLUNA_TEL + "TEXT, "+ COLUNA_DNASC + "TEXT," + "TEXT, "
                    + COLUNA_DNASC + "TEXT," + COLUNA_EMAIL + "TEXT, " + COLUNA_CHAVE + "TEXT, " +
                    COLUNA_SENHA + "TEXT ,";
            db.execSQL(QUERY_COLUNA);

    String QUERY_COLUNA2 = " CREATE_TABLE " + TABELA_INCIDENTE + "("
            + COLUNA_CODINC + " INTERGER PRIMARY KEY autoincrement, " + COLUNA_TIPOINC +  " TEXT, " + COLUNA_DATAINC + "TEXT, "
            + COLUNA_PONTOREF + "TEXT," + COLUNA_LONGITUDE + "TEXT, " ;
    db.execSQL(QUERY_COLUNA2);

        String QUERY_COLUNA3 = " CREATE_TABLE " + TABELA_TIPOINC + "("
                + COLUNA_CODI + " INTERGER PRIMARY KEY autoincrement, " + COLUNA_NOMEINC +  " TEXT, ";
        db.execSQL(QUERY_COLUNA3);

        String QUERY_COLUNA4 = " CREATE_TABLE " + TABELA_HISTORICO + "("
                + COLUNA_CODHIS + " INTERGER PRIMARY KEY autoincrement, " + COLUNA_NOMEHIS +  " TEXT, ";
        db.execSQL(QUERY_COLUNA4);

}


    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {

    }

    public void apagarUsuario(int id)
    {
        String where = BancodeDados.COLUNA_COD+ "="+ id;

        SQLiteDatabase db = this.getWritableDatabase();
        db.delete(BancodeDados.TABELA_USUARIO,where,null);
        db.close();
    }


    //Não sei chamar esse método.
    // A dificuldade é que ele terá que mostrar os dados assim que clicar no perfil, não terá  uma tela de pesquisa//

    public modUsuario consultar() {

        modUsuario p = new modUsuario();

        Cursor c = getReadableDatabase().rawQuery("select * from TABELA_USUARIO where idEmail=?", new String[]{p.getIdEmail()});

        if (c.moveToNext()) {
            p.setIdNome(c.getString(1));
            p.setIdNasc(c.getString(2));
            p.setIdTel(c.getString(3));
            p.setIdEmail(c.getString(4));
            p.setIdChave(c.getString(5));
            p.setIdSenha(c.getString(6));
            return p;
        }

        c.close();
        return null;

    }

    //método sem erro, porem não consigo compilar por causa dos outros erros

     public long inserirUsuario(ContentValues cv){
        SQLiteDatabase db =  this.getWritableDatabase();
        long id = db.insert("TABELA_USUARIO", null,cv);
        return id;
    }

    //método sem erro, porem não consigo compilar por causa dos outros erros

    public long cadastrarInc(ContentValues cv){
        SQLiteDatabase db =  this.getWritableDatabase();
        long id = db.insert("TABELA_INCIDENTE", null,cv);
        return id;
    }


public boolean logar(modUsuario p)
{


    Cursor c = getReadableDatabase().rawQuery("select * from TABELA_USUARIO where idEmail = ? and idSenha=?", new String[]{p.getIdEmail()
            , p.getIdSenha()});

    if ( c.moveToNext()) {
        c.close();
        return true;
    }
        c.close();
    return false;
    }



}